# Getting root, and the circular dependency in the way

The ordering here is forced, and it is not the ordering you would choose. It is
worth understanding *why* before you start, because the natural plan —
"back everything up first, then unlock" — is impossible on this device.

## Every read path is closed before the unlock

| Path | Status |
|---|---|
| BROM (`0e8d:0003`) | never enumerates, no key combination produces it |
| Preloader (`0e8d:2000`) | enumerates, but speaks only TCL's 8-byte protocol — mtkclient fails identically over libusb and `--serialport` |
| `fastboot boot <recovery>` | `not allowed in locked state`, and [does not work unlocked either](traps.md#5-fastboot-boot-does-not-work-on-this-lk) |
| `adb shell` + `dd` | no root, and root is the thing you are trying to get |

So **the unlock must come first, and the backup second.** That is the opposite
of every sane instinct, and it means you run the destructive step with no image
to restore. There is no way around it on this hardware.

## The unlock

```sh
tools/bootseq.py FASTBOOT        # phone OFF, battery IN, plug in
fastboot flashing unlock         # WIPES /data
```

LK prints `Start unlock flow` and then **prompts on the handset** — volume-up to
confirm. Afterwards `unlocked: yes` and `secure: no`.

**The factory reset costs more than `/data`.** Package enable/disable state lives
in `/data/system/packages.xml`, so the reset **re-enables the OTA updater**. On
this family, [flip2 issue #42](https://github.com/neutronscott/flip2/issues/42)
reports newer builds removing the `*#*#33284#*#*` code that is the only way to
turn ADB on. If an OTA lands in that window you lose ADB permanently, with no
route back.

> **No SIM and no Wi-Fi after the reset until the updater is disabled again.**
> `tools/install-fota-guard.sh` makes that self-healing on every boot.

Also lost and needing redoing: the ADB RSA authorisation, the `*#*#33284#*#*`
enablement, developer options, and the OEM-unlock toggle.

## The read path: a recovery with `su`

Since `fastboot boot` is dead, a recovery image has to be **flashed** to be used.
neutronscott's `recovery2.img` ships `su` and `busybox`:

```
http://scottn.us/downloads/recovery2.img
```

**Plain HTTP only — that host serves nothing over TLS.** Verify what you get:

```
sha256  394ad6bb38321565b121dec8c5dff098cd238919b766f9cbc0c994f4f0a376ac
size    25,165,824 bytes   (exactly partition-size:boot, and :recovery)
```

Flashing it **destroys your stock recovery**, and you cannot back that up first —
reading it needs the root it is the only way to obtain. That trade is
unavoidable. It is the least-bad partition to lose: nothing else depends on it,
factory reset still works from Settings, and **it cannot brick the phone**
because `boot` is untouched and LK boots `boot` by default.

Notably, a recovery from a *different* build of this family (ours was `KEE7` /
2021-09 against a `UPCI` / 2024-12 device) booted fine. Recovery is a
self-contained kernel+ramdisk and does not have to match `/system`.

```sh
fastboot flash recovery recovery2.img
fastboot reboot recovery          # works; adb reboot bootloader does NOT
tools/dump-from-recovery.sh       # 41 partitions
```

`dump-from-recovery.sh` uses `busybox stty raw` before each `dd` — without it
adb's line discipline mangles binary on the way out and **every image is
silently corrupt**.

## Then patch, on the phone

```sh
tools/setup-magisk.sh                       # extracts the armeabi-v7a kit
tools/patch-boot.sh <dump>/boot.img         # runs boot_patch.sh ON the device
tools/flash-boot-from-recovery.sh <dump>/magisk-patched-boot.img
```

Never patch in an emulator — see
[trap 2](traps.md#2-patching-magisk-on-an-arm64-emulator-bricks-a-32-bit-device).

## Root comes *last*

There is a second circular dependency, and it surprises people:

```
writing /data/adb           needs root
root from adb               needs MagiskSU to grant it
MagiskSU grants nothing     without the Magisk app to approve the request
installing the Magisk app   needs the vendor install-block lifted
```

So the property that lifts the install block **cannot** be set the tidy way
(a `/data/adb/post-fs-data.d/` script). It has to be baked into the boot image,
via `overlay.d`. `tools/inject-endurance.sh` does that.

`/data` cannot be reached from recovery either — it is metadata-encrypted
(`dm-default-key`) and recovery has no dm devices at all, so that shortcut is
genuinely closed rather than merely awkward.

Once installs work, install the Magisk app, let it do its setup reboot, then
[grant shell root](traps.md#7-magisk-stores-a-deny-after-a-prompt-timeout).

## If it goes wrong

| Symptom | Response |
|---|---|
| Bootloop after flashing boot | `tools/flash-boot-from-recovery.sh <dump>/boot.img` — back to stock |
| Recovery won't boot | `boot` is untouched; Android still starts. Reflash recovery |
| Wedged fastboot (`getvar` hangs) | Battery pull. Caused by flashing/booting a **malformed** image |
| Phone unresponsive | Battery out, 10 s, retry. The bootrom cannot be bricked |

Do **not** run `mtk.py wf mmcblk0boot0` — that is what wiped the GPT in
[flip2 issue #55](https://github.com/neutronscott/flip2/issues/55).
