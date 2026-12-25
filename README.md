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
cp local_manifests/flourite.xml .repo/local_manifests/
repo sync -c -j4 --force-sync --no-clone-bundle --no-tags
  
