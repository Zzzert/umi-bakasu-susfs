# Build notes

## Base

- Source: `omertrans678/xiaomi-umi-sukisu-susfs`, branch `main`
- Linux version: `4.19.325-cip135-st19`
- Device: Xiaomi Mi 10 `umi` (SM8250)
- BakaSU: `Baka-SU/BakaSU` commit `c4dd19060856d132713a944f5d084e8b20144127`
- SUSFS: `v2.3.0`

## Changes in this build

- Replaced the kernel-side SukiSU driver with BakaSU.
- Selected BakaSU manual hook initially, then switched the final build to `CONFIG_KSU_SUSFS=y` and BakaSU's SUSFS inline hook.
- Enabled SUSFS 2.3.0 features: SUS_PATH, SUS_MOUNT, SUS_KSTAT, SPOOF_UNAME, ENABLE_LOG, HIDE_KSU_SUSFS_SYMBOLS, SPOOF_CMDLINE_OR_BOOTCONFIG, OPEN_REDIRECT, SUS_MAP.
- Kept the upstream same-source ramdisk + DTB and stock dtbo.
- Build used Ubuntu clang 14.0.6 and LLD 14.0.6, `make O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 -j2 Image`.

## Repack parameters

- boot image header v2
- Android 13.0.0, os_patch_level 2024-03
- page size 0x1000
- kernel offset 0x8000
- ramdisk offset 0x1000000
- tags offset 0x100
- dtb offset 0x1f00000
- upstream reference ramdisk + DTB
- stock dtbo kept on device

## Notes

The BakaSU code used for this build was patched for compatibility with SUSFS v2.3.0 (some newer SUSFS UID-filter APIs were not present in the 2.3.0 kernel code). The resulting kernel reports BakaSU 35341/7 and SuSFS v2.3.0.

See `config/umi_bakasu_defconfig` and `config/config-built-susfs` for the configuration used.
