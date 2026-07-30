# Unlocking a TCL 4058-family flip phone from macOS

Notes and working tools from rooting a **TCL 4058G** (`Gflip6_NA_OM`, MT6739,
Android 11) on an Apple Silicon Mac, so that it could run a sideloaded app.

Two reasons this exists:

1. **Everything in this community assumes Windows or Linux.** flip2's
   `autobooter.py` reads COM ports out of the Windows registry; mtkclient is
   broken at import on any Mac without macFUSE. Both are fixed here.
2. **Most of the time was lost to failures that produce no error message.** A
   property that reads empty whether or not it is set; an init `.rc` command
   silently deleted at parse time; `dd` half-succeeding and exiting 0. Those are
   written up in detail, because they are what actually costs you the day.

If you only read one file, read **[`docs/traps.md`](docs/traps.md)**. The first
two entries are not TCL-specific and will bite you on other hardware.

## Is this for you?

**Directly:** TCL 4058-family flip phones (4058G/4058W/T408DL/4058E and
relatives) on macOS.

**Partly, and worth reading anyway:**

- Anyone whose `ro.vendor.*` property "won't set" — [trap 1](docs/traps.md#1-getprop-cannot-see-vendor_default_prop-it-reads-empty-either-way)
  is very likely your bug, and `getprop` is lying to you.
- Anyone Magisk-patching a **32-bit-only** Android device — [trap 2](docs/traps.md#2-patching-magisk-on-an-arm64-emulator-bricks-a-32-bit-device)
  will save you an unexplainable bootloop.
- Anyone injecting boot scripts through Magisk's `overlay.d` — [trap 3](docs/traps.md#3-init-rc-rules-that-fail-silently).
- Any MediaTek device on macOS — [`docs/macos-setup.md`](docs/macos-setup.md).

## What's here

```
docs/traps.md              every silent failure, ordered by cost
docs/macos-setup.md        toolchain, the mtkclient patches, bootseq
docs/recovery-and-dump.md  the forced ordering, and why backup can't come first
docs/keymap.md             the 4058G keypad, read from the stock .kl files
tools/                     twelve scripts, all run against real hardware
mtkclient-macos-fuse.patch the macFUSE import fix
```

### Tools

| | |
|---|---|
| `bootseq.py` | macOS port of flip2's autobooter — the only way into fastboot |
| `usbwatch.sh` | tells "never enumerated" apart from "enumerated, handshake failed" |
| `recon.sh` | read-only device survey |
| `setup-mtkclient.sh` / `mtk` | vendored mtkclient with the right interpreter and cwd |
| `backup.sh` | BROM-mode backup (**see the warning below**) |
| `dump-from-recovery.sh` | 41 partitions out of a recovery with `su` |
| `setup-magisk.sh` | extracts the **armeabi-v7a** Magisk kit, asserts every binary is 32-bit ARM |
| `patch-boot.sh` | runs Magisk's `boot_patch.sh` **on the phone**, then verifies the injected `/init` is 32-bit |
| `flash-boot-from-recovery.sh` | writes a boot image and **reads it back** to prove it landed |
| `inject-endurance.sh` | bakes the vendor-unblock property into the ramdisk via `overlay.d` |
| `install-fota-guard.sh` | re-disables the OTA updater on every boot |

The scripts carry their reasoning in comments — usually naming the specific
failure that forced the code. They are meant to be read, not just run.

## The short version of the route

`fastboot` is only reachable through a 2–3 second preloader window
(`adb reboot bootloader` does **not** work). BROM never enumerates and mtkclient
cannot talk to this preloader at all, so there is **no way to read flash before
unlocking** — the backup cannot come first, however much you want it to.

```
bootseq.py FASTBOOT  ->  fastboot flashing unlock   (WIPES, confirm on handset)
   -> flash recovery2.img   (destroys stock recovery; unavoidable)
   -> dump-from-recovery.sh -> your own stock boot.img
   -> patch-boot.sh         (on the phone, never an emulator)
   -> flash-boot-from-recovery.sh
   -> inject-endurance.sh   (vendor install-block, baked into the ramdisk)
   -> install the Magisk app -> grant shell root
```

Full reasoning in [`docs/recovery-and-dump.md`](docs/recovery-and-dump.md).

## ⚠️ Do not publish your partition dumps

There is no stock-firmware ROM in this repo, and you should not create one from
your own handset either.

- **`proinfo` carries your IMEI.** Publishing it lets anyone flash your identity
  onto their phone — illegal in many jurisdictions.
- **`nvram` / `nvdata` / `nvcfg` / `persist` / `protect1` / `protect2` carry
  per-unit RF calibration.** Flashing yours onto another handset doesn't just
  fail; it can leave its radio transmitting wrong.
- `strings` finding no IMEI **is not clearance** — it is BCD-encoded in nvram.
  Treat that whole set as sensitive by construction.

Keep your dumps. Restore from your dumps. Do not upload them.

## Credit

The route itself is [neutronscott/flip2](https://github.com/neutronscott/flip2)'s
— `recovery2.img`, the `autobooter` concept, and the `create-boot` `.rc` recipe
that finally worked all come from there. This repo is the macOS port, plus the
failure modes that cost the most to rediscover.

Magisk is [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk).

## Warning

Unlocking wipes the device and the write steps can bootloop it. Everything here
was run against exactly one handset — a 4058G on build
`UPCI`/`RP1A.200720.011`. **Your build is probably different.** Read
`docs/traps.md` before running anything, and keep your own `boot.img` where you
can find it. No warranty; you can brick your phone.
