# macOS setup

Everything in the flip2 community assumes Windows or Linux. This is what it
takes on a Mac, including two things that make the standard instructions fail
outright.

## Toolchain

```sh
brew install --cask android-platform-tools   # adb 1.0.41, fastboot
brew install openjdk@17 libusb
brew install python@3.13                     # or any >= 3.10, see below
```

No Android Studio is required for any of this.

## mtkclient needs Python 3.10+, not the 3.9 its README claims

`Library/Exploit/heapbait.py` uses PEP 604 `HeapParams | None` annotations,
which are a **syntax error** before 3.10. On a stock macOS (which ships 3.9)
mtkclient fails at import with no useful message.

Run it under an explicit modern interpreter. `tools/mtk` wraps this so every
invocation uses the right one from the right directory.

## mtkclient dies at import without macFUSE, and its own guard is wrong

Two places do:

```python
try:
    from mfusepy import ...
except ImportError:
    ...
```

but `mfusepy` raises **`OSError('Unable to find libfuse')`**, not `ImportError`.
So the guard misses, and the whole CLI is unusable on any Mac without a kernel
extension installed — for a feature you are never going to call.

**Do not install macFUSE to work around this.** It wants a kext approval and a
reboot for nothing. Patch the guards instead:

```sh
patch -p1 < mtclient-macos-fuse.patch   # see mtkclient-macos-fuse.patch
```

which changes both to `except (ImportError, OSError):`. The author's own no-op
fallbacks were already there and correctly guarded at the call site.

Also skip `pyside6`/`shiboken6` from `requirements.txt` — GUI only, and the most
fragile part of the install.

## Getting into fastboot: `bootseq.py`

`adb reboot bootloader` does **not** reach fastboot on this device — it just
reboots Android. The only route is a magic command sent to the preloader during
its brief window at power-up.

The preloader publishes a USB CDC-ACM interface (`0e8d:2000`, "MT65xx
Preloader") for roughly **2–3 seconds** on every power-up. It accepts an 8-byte
string telling it to stop and enter another mode; it answers `READY` plus the
last three characters reversed, so `FASTBOOT` is confirmed by `READYTOO`.

```sh
tools/bootseq.py FASTBOOT       # arm it FIRST -- it waits
# then: phone OFF, BATTERY IN, plug USB in, press nothing
```

Three things the existing tools get wrong on macOS:

- **flip2's `autobooter.py` reads COM ports out of the Windows registry.**
  plugnburn's original takes a fixed device path. Neither works here: the port
  is `/dev/cu.usbmodem<something>` and it only exists *inside* that 2–3 second
  window, so the name cannot be known in advance and must be polled for.
- **`cu.*`, not `tty.*`.** The `tty` device blocks on open waiting for carrier
  detect, which a preloader never asserts. `cu.*` is the callout node and opens
  immediately. Getting this wrong looks like a hang, not an error.
- **Battery IN**, which is the opposite of the usual MediaTek advice. The
  preloader runs fine on USB power alone, but whatever it hands off to does not
  — with the battery out this device reached FASTBOOT, browned out, and went
  black before enumerating.

`BOOTSEQ_TIMEOUT=1800` keeps the listener alive if you are not the one holding
the phone.

## BROM and mtkclient: ruled out on this device

Worth knowing before you spend a day on it, as we did.

BROM (`0e8d:0003`) **never appears on the bus**, no matter which keys are held.
Only the preloader (`0e8d:2000`) does. mtkclient sees the preloader and fails the
handshake **identically over libusb and `--serialport`**, which points at TCL's
preloader simply not implementing MediaTek's standard handshake — it speaks only
its own 8-byte command protocol.

That is why flip2 built `autobooter` rather than using mtkclient, and it is why
the read path has to be recovery-with-`su` instead. See
[`recovery-and-dump.md`](recovery-and-dump.md).

`tools/usbwatch.sh` is useful here — "it didn't connect" was hiding two
genuinely different failures (never enumerated vs enumerated and handshake
failed).
