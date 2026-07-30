# Traps

Every one of these cost real time. They are ordered by how much, and how widely
they apply — the first two are not TCL-specific and will bite you on other
hardware.

---

## 1. `getprop` cannot see `vendor_default_prop`. It reads empty either way.

**Applies to: any Android device, any `ro.vendor.*` property.**
**Cost: ~8 flash-and-reboot cycles debugging a system that already worked.**

`ro.vendor.tct.endurance` resolves to the `vendor_default_prop` SELinux context.
`adb shell` cannot open that context's property area — and *both* property
lookup paths then fail closed, returning empty:

- `getprop | grep <name>` — `__system_property_foreach` **silently skips any
  context the caller cannot open**. The property is simply absent from the list.
- `getprop <name>` — `__system_property_find` resolves the name into the same
  unopenable area and returns nothing.

So the property reads empty **whether or not it is set**. Proven side by side on
one boot, once root was available:

```
getprop ro.vendor.tct.endurance                 ->  []
su -c 'getprop ro.vendor.tct.endurance'         ->  [true]
su -c 'getprop | grep endurance'  ->  [ro.vendor.tct.endurance]: [true]
```

What made this so convincing a lie: **52 other `ro.vendor.*` properties read
fine** from shell. They live in `vendor_mtk_default_prop` and
`exported_default_prop` — different contexts. A readable neighbour proves
nothing about yours.

> **Check with `getprop -Z <name>` before trusting any read**, and validate the
> *effect* (does an APK install?) rather than the property.

---

## 2. Patching Magisk on an arm64 emulator bricks a 32-bit device

**Applies to: any 32-bit-only Android device (no `ro.product.cpu.abilist64`).**
**Cost: would have been an unexplainable bootloop.**

`boot_patch.sh` contains:

```sh
./magiskboot cpio $RAMDISK "add 0750 init magiskinit"
```

It injects whichever `magiskinit` sits **in its own directory** and makes it
`/init`. In the Magisk app's normal flow that directory is the app's native
library dir — so the injected binary is the ABI of *the machine doing the
patching*, not the target.

Patch on an arm64 emulator for an `armeabi-v7a` device and you write a **64-bit
`/init` onto a CPU that cannot execute one**. PID 1 is an unrunnable ELF. There
is nothing in the resulting image to indicate why.

**Fix:** run Magisk's own `boot_patch.sh` *on the target device*, in a recovery
that has `su`. The ABI is then correct by construction. `tools/patch-boot.sh`
does this, and afterwards **re-extracts the injected `/init` and asserts it is
32-bit ARM** — keep that check, it is the difference between finding this in a
second and finding it in a bootloop.

(Apple Silicon also cannot execute AArch32 at all, so an `armeabi-v7a` emulator
would be full software emulation. There is no good emulator answer here.)

---

## 3. init `.rc` rules that fail *silently*

**Applies to: anything injected via Magisk's `overlay.d`.**

Each of these produces no error, no log line, and no observable difference from
"the command ran and did nothing":

| Rule | Failure mode |
|---|---|
| **No `$` anywhere** | init treats `$` as the start of a property expansion and **drops the entire command at parse time** if it cannot expand it. A stray `echo rc=$?` silently deleted every command containing it |
| **Always give `<seclabel> <user> <group>`** | a bare `exec -- cmd` is dropped outright. `exec u:r:magisk:s0 root root -- cmd` works |
| **`setprop` is refused from a child process** | markers set by `exec ... sh -c "... setprop ..."` never appear. `resetprop -n` works fine from a child — use it to report instead |
| **No nested quotes** | `sh -c "... 'inner' ..."` never runs. A plain `sh -c "..."` containing spaces *is* fine |

Because the *diagnostic* mechanism is subject to the same rules, it is very easy
to build an instrument that reports failure when it never ran. Verify your
markers independently before trusting them.

---

## 4. Magisk's own failures are silent by construction

Do not go hunting for an error message; there isn't one, and this is deliberate:

- Magisk's vendored bionic `#define`s `async_safe_format_log(...)` to a **no-op**
  (`include/api/hacks.h`), so every internal `__system_property_add` failure
  message is compiled out.
- `SysProp::add()` **discards the return value** of `__system_property_add2`.
- `resetprop`'s set mode **always exits 0**, success or failure.
- `resetprop -v` doesn't help — its debug line fires *before* and regardless of
  the outcome.

Instrument externally. Do not wait for stderr.

Also: `resetprop` forces `skip_svc = true` for any key starting with `ro.`, so
`-n` is implied there and you *cannot* route a read-only property through
`property_service` via resetprop.

---

## 5. `fastboot boot` does not work on this LK

Tested with a real image, both locked and unlocked:

```
locked:    Booting  FAILED (remote: 'not allowed in locked state')
unlocked:  Booting  FAILED (usb_read failed with status e00002ed)   -> then boots Android
```

The locked-state refusal reads like "implemented, merely gated". It is not — it
is a check sitting in front of a code path that does not work at all.

**Consequence:** you cannot test a boot image without writing it. Every attempt
is a real flash with a real bootloop risk, and your stock `boot.img` is the only
thing behind it.

**A malformed image wedges LK's command channel** (`fastboot devices` still
lists the phone, every `getvar` hangs, needs a battery pull). A *valid* image is
refused cleanly and the channel survives. So the rule is about malformedness,
not about `boot`.

---

## 6. `dd` to a block device will half-succeed and say nothing

A truncated image writes cleanly over the head of a partition and leaves the
previous image's tail behind — booting into something that is neither. `dd`
reports `24+0 records out` and exits 0.

This actually happened: an `adb exec-out` pull was killed by a timeout, leaving a
5,586,941-byte file where 25,165,824 was expected. It was written **twice**
before a read-back explained it.

`tools/flash-boot-from-recovery.sh` therefore:
1. requires the image to be **exactly** partition-sized (not merely "fits"),
2. hashes the image again **after** pushing it to the device,
3. reads the partition back and compares SHA-256 before you are allowed to reboot.

---

## 7. Magisk stores a *deny* after a prompt timeout

`Settings → Superuser access` being `Apps and ADB` is not sufficient. The first
`su` request raises a dialog with a **10 second** timeout. If nobody answers it,
Magisk writes a **deny policy** for that uid — and every later request then fails
*instantly, with no prompt at all*.

That looks exactly like a broken setting. Fix it in **Superuser tab →
`[Share dUID] com.android.shell` → toggle on**.

---

## 8. On a 240×320 D-pad handset you cannot reach Magisk's settings

There is no navigation path to the settings gear. Drive the UI over adb instead:

```sh
adb shell input keyevent KEYCODE_WAKEUP    # uiautomator returns a null root if asleep
adb exec-out screencap -p > /tmp/s.png     # then just look at it
adb shell uiautomator dump /sdcard/ui.xml  # exact tap coordinates
adb shell input tap <x> <y>
adb shell input swipe 120 270 120 70 300   # scroll down
```

The `uiautomator` dump is far more reliable than reading coordinates off a
screenshot, and a screenshot is far more reliable than guessing which screen you
are on.

---

## 9. The vendor install block reports the wrong error

On this platform the APK install refusal surfaces as:

```
adb: Failure [INSTALL_FAILED_INSUFFICIENT_STORAGE: Failed rename]
```

with **11 GB free**. Storage is irrelevant. The real event is in logcat:

```
PackageManager: mIsAllowInstall= false,APK_INSTALL_FINISH=true
PackageManager: App forbidden installation <pkg>
```

TCL patched `PackageManagerService` itself. `strings` on
`/system/framework/services.jar` shows `mIsEndurance`, `mIsAllowInstall` and
`ro.vendor.tct.endurance` together, and that property is the **only** `tct`
property in the whole jar — so there is exactly one gate, not two.

Separately: testing an install too early gives `cmd: Can't find service:
package`, which just means `system_server` isn't up. Wait for
`sys.boot_completed=1`.

---

## 10. `adb reboot bootloader` does not reach fastboot

It performs an ordinary reboot back into Android. Fastboot on this device is
only reachable through the preloader command window — see
[`macos-setup.md`](macos-setup.md) and `tools/bootseq.py`.

`adb reboot recovery` and `fastboot reboot recovery` both work normally.
