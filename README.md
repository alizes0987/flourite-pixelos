# flourite-pixelos

Unofficial PixelOS 17 (Android 17) bring-up for Redmi Note 15 Pro+ / POCO M8 Pro 5G (`flourite`).

Status: builds a flashable zip; on-device boot and hardware support are not yet validated. Experimental.

## Requirements

- PixelOS `seventeen` source tree
- Stock firmware dumps `OS3.0.306.0.WPRMIXM` (global) and `OS3.0.318.0.WPRCNXM` (China):
  https://github.com/xiaomi-flourite-sm7635/firmware_xiaomi_flourite/releases/tag/global-306-cn-318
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

## Changes in this tree

- Added `custom_flourite` PixelOS product definition.
- Excluded 9 audio blobs that are provided by source builds.
- Removed duplicated VINTF manifest HAL declarations and a duplicate SELinux genfs entry.
- Kernel fork adds required UAPI headers and an `extract-cert` workaround for OpenSSL without ENGINE symbols.
- Kernel build repo pins the updated kernel revision in `sources.json`.

## Warnings

- Recovery images cannot be hot-booted on this device (`fastboot boot recovery.img` is not supported). Use an installed [OrangeFox recovery](https://xdaforums.com/t/recovery-unofficial-flourite-15-orangefox-recovery-project.4793303/) to flash the ROM zip, or flash the recovery image to its recovery partition.
- Do not flash `persist`, `modemst1/2`, `fsg` or `fsc`.
- Do not relock the bootloader.
- Builds use test keys. Keep a signed stock rescue package and a full data backup.
- `out/`, extracted firmware dumps and `vendor/xiaomi/flourite` blobs are not committed.
