# The 4058G, as measured

Everything here came off a real handset, not a spec sheet. Your build is
probably different — check rather than assume.

## The unit this was done on

| | |
|---|---|
| Model / codename | `4058G` / `Gflip6_NA_OM` |
| Build | `TCL/4058G/Gflip6_NA_OM:11/RP1A.200720.011/UPCI:user/release-keys`, 20 Dec 2024 |
| SoC | MT6739, **32-bit only** — `zygote32`, `armeabi-v7a`, no `abilist64` |
| RAM | 916 MB total, `dalvik.vm.heapgrowthlimit=128m` |
| Screen | 240×320, **density 160 (mdpi)** — a true 240×320 dp canvas |
| Launcher | stock AOSP `com.android.launcher3` |
| Storage | ~11 GB free on `/data` |

Three of those matter more than they look:

- **Density is 160**, so the UI gets the full 240×320 dp. Had TCL shipped 240 dpi
  it would be 160×213 and every measurement would halve.
- **The launcher is stock Launcher3**, so a sideloaded app does appear in the
  drawer — confirmed, not assumed.
- **32-bit only.** This is what makes [trap 2](traps.md#2-patching-magisk-on-an-arm64-emulator-bricks-a-32-bit-device)
  fatal, and it means any native dependency must ship `armeabi-v7a`.

## What the bootloader reports

```
product              gflip6
version-bootloader   gflip6-8535569-20220816183917-20241220171251
version-baseband     MOLY.LR12A.R3.MP.V179.5.P53
hw-revision          cc00
max-download-size    0x8000000     (128 MB)
partition-size:boot  0x1800000     (24 MB)
partition-size:recovery 0x1800000  (24 MB -- same as boot)
slot-count           0             (A-only)
```

`boot` and `recovery` being identically sized is why `recovery2.img` is exactly
25,165,824 bytes and fits either.

## Values the Magisk installer needs

`boot_patch.sh` honours these as env vars. Pass them explicitly — `get_flags()`
reads mounts that look different inside recovery and will get them wrong there.
Measured on the live stock device *before* unlocking:

| Flag | Value | Because |
|---|---|---|
| `KEEPVERITY` | `true` | `/` is `/dev/block/dm-3`, not `rootfs` → system-as-root |
| `KEEPFORCEENCRYPT` | `true` | `/data` on `dm-6`, `ro.crypto.state=encrypted` |
| `PATCHVBMETAFLAG` | `false` | a real `vbmeta` exists (`mmcblk0p36`) |
| `LEGACYSAR` | `false` | no `skip_initramfs` in `/proc/cmdline` |
| `PREINITDEVICE` | `persist` | exists (`mmcblk0p4`), survives factory reset |

Other useful readings:

```
ro.product.cpu.abi          armeabi-v7a    <- decides which magiskinit to inject
ro.build.version.sdk        30
ro.boot.dynamic_partitions  true
```

## Boot image headers

Useful for telling images apart — the `name` field encodes the build:

```
ours (stock boot)     name: BUPCI1I0CT00    header v2, page 2048, dtb 70274
recovery2.img         name: RKEE7170CT00    header v2, page 2048, dtb 70239
```

`B`/`R` for boot/recovery, then the build tag (`UPCI` vs `KEE7`). Both carry
their own dtb; `recovery2.img` additionally has a `recovery_dtbo`. Kernel is a
raw ARM32 image (starts `0000a0e1`, an ARM `nop`), ramdisk is gzip.

Note the KEE7 recovery booted fine on UPCI hardware — recovery is a
self-contained kernel+ramdisk and does not have to match `/system`.

## Partitions

49 exist by name. The set worth dumping (all confirmed present):

```
boot vendor_boot dtbo vbmeta vbmeta_system vbmeta_vendor lk lk2 recovery logo
para boot_para seccfg md1img md1dsp md_udc nvram nvdata nvcfg proinfo protect1
protect2 persist oempersist efuse expdb flashinfo frp loader_ext1 loader_ext2
mcupmfw spmfw gz1 gz2 tee1 tee2 sec1 otp oembin swversion
```

`lk`/`lk2` and `gz1`/`gz2` come back byte-identical — they are mirrored pairs.

**`proinfo`, `nvram`, `nvdata`, `nvcfg`, `persist`, `protect1`, `protect2` are
unit-specific** (IMEI, RF calibration). See the warning in the README.

## Enabling ADB

Dial `*#*#33284#*#*`. This is a resource an OTA can take away —
[flip2 #42](https://github.com/neutronscott/flip2/issues/42) reports newer
builds removing the code. Disable the updater and keep it disabled;
`tools/install-fota-guard.sh` re-asserts it every boot.

Note the OEM-unlock toggle needs the Build-number-×7 ritual **on the handset**.
The shell cannot do it: `settings put global development_settings_enabled 1`
alone is not enough, and component changes raise
`SecurityException: Shell cannot change component state`.
