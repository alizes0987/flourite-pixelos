# flourite-pixelos

Unofficial PixelOS 17 (Android 17) bring-up for Redmi Note 15 Pro+ / POCO M8 Pro 5G (`flourite`).

Status: builds a flashable zip; on-device boot and hardware support are not yet validated. Experimental.

## Requirements

- `git-lfs` installed (needed by `repo init --git-lfs`)
- PixelOS `seventeen` source tree
- Stock firmware dumps `OS4.0.1.0.XPRMIXM` (global) and `OS4.0.1.0.XPRCNXM` (China), extracted from the stock OS4 OTA packages
- About 16 GB RAM (32 GB recommended), Linux host, Android build dependencies
   
## Sync
   
```bash
repo init -u https://github.com/PixelOS-AOSP/android_manifest.git -b seventeen --git-lfs
mkdir -p .repo/local_manifests
curl -L -o .repo/local_manifests/flourite.xml \
  https://raw.githubusercontent.com/alizes0987/flourite-pixelos/main/local_manifests/flourite.xml
repo sync -c -j4 --force-sync --no-clone-bundle --no-tags
```

## Extract vendor blobs

```bash
python3 tools/extract-utils/extract.py --keep-images -- /path/to/china
PYTHONPATH=tools/extract-utils python3 device/xiaomi/flourite/extract-files.py \
  /path/to/global --china-source /path/to/china \
  --global-modem /path/to/global/modem.img --china-modem /path/to/china/modem.img
```

## Build

```bash
# dataipa trace headers expect this path
ln -sfn xiaomi/flourite-source-modules kernel/sm7635-modules

source build/envsetup.sh
lunch custom_flourite-cp2a-userdebug
m kernel -j8
m pixelos -j8
```

Output:

```text
out/target/product/flourite/PixelOS_flourite-*.zip
out/target/product/flourite/recovery.img
```
## Installation

```bash
fastboot flash recovery recovery.img
fastboot reboot recovery
adb sideload PixelOS_flourite-*.zip
```

Download `recovery.img` and the split ROM zip parts from the same release page.
Merge the parts first and verify `SHA256SUMS` before flashing.
In recovery choose Apply update -> Apply from ADB. For the first installation,
format data/factory reset. Flashing recovery replaces any existing
OrangeFox/user recovery; keep the OrangeFox image if you want to restore it.

Do not use `fastboot boot recovery.img`; recovery images cannot be hot-booted
on this device. OrangeFox/TWRP is not guaranteed to install this payload OTA
package.

## Changes in this tree

- Added `custom_flourite` PixelOS product definition.
- Excluded 9 audio blobs that are provided by source builds.
- Removed duplicated VINTF manifest HAL declarations and a duplicate SELinux genfs entry.
- Kernel fork adds required UAPI headers and an `extract-cert` workaround for OpenSSL without ENGINE symbols.
- Kernel build repo pins the updated kernel revision in `sources.json`.
- Updated the stock firmware base from OS3 to OS4 (global OS4.0.1.0.XPRMIXM + China OS4.0.1.0.XPRCNXM).
- Added OS4 WFD parser/session libraries and removed obsolete OS3 camera fixups and missing blobs.

## Warnings

- Do not use `fastboot boot recovery.img`; recovery images cannot be hot-booted on this device.
- The ROM zip is a payload-based AOSP OTA package. OrangeFox/TWRP is not guaranteed to install it; use the PixelOS recovery image.
- **Firmware note:** the OTA payload firmware partitions match OS4.0.1.0.XPRMIXM. This is not an OS3 downgrade on OS4 devices, but it writes the global OS4 firmware to the device. Do not flash on OS3 firmware unless you accept an OS4 firmware upgrade.
- The OS3 camera compatibility fixups were removed for the OS4 base; camera functionality is untested.
- Modem/baseband partitions (`modem`, `modemst1/2`, `fsg`, `fsc`) and `persist` are NOT included in the OTA.
- Do not relock the bootloader.
- Builds use test keys. Keep a signed stock rescue package and a full data backup.
- `out/`, extracted firmware dumps and `vendor/xiaomi/flourite` blobs are not committed.
