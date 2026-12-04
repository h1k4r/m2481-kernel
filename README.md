# Meizu 21 Pro (m2481) GKI 6.1 baseline

Kernel tree for the Meizu 21 Pro (`m2481`, Snapdragon 8 Gen 3) built on
**AOSP `kernel/common` `deprecated/android14-6.1-2023-10`** (Linux 6.1.25,
commit `0d8921531`), kept ABI/KMI-compatible with the stock Flyme boot image
so that all stock vendor modules (471 `.ko`) load unchanged.

This is a *clean* baseline: no root, no hiding logic.

## Branches

| Branch | Flyme | Notes |
|---|---|---|
| `m2481-flyme-12.6` | 12.6 | stock config/ABI taken from Flyme 12.6.0.0A |
| `m2481-flyme-12.7` | 12.7 | 12.6 + deltas required by 12.7 |

Each branch is a plain series of commits on top of the upstream base.
Flyme 12.7 note: `config`, `abi` list and `Module.symvers.stock` are still the Flyme 12.6 baseline
(only one extra hook, `android_vh_watermark_scale_factor`, is added on this branch). Re-extract them
from a stock 12.7 boot image for an exact match. Use a stock 12.7 `boot.img` for repacking.

Use `git log 0d8921531..` / `git format-patch 0d8921531` to export.

## Layout of the m2481 additions

- `arch/arm64/configs/m2481_stock_defconfig` - stock config (extracted from `/proc/config.gz`, vendor-internal paths removed)
- `android/abi_gki_aarch64_m2481` - exported symbol list of the stock `vmlinux`
- `android/m2481/Module.symvers.stock` - stock KMI symbols with CRCs
- `scripts/m2481/` - build and verification tools
  - `check_kcfi.py` - verify kCFI type hashes against the stock modules
  - `check_krcrc_symvers.py` - KMI/CRC audit, locks `__kcrctab` to stock values
  - `repack_avb_boot.py` - repack `Image` into a stock-compatible boot image
  - `build_m2481_boot.sh` - build, verify, pack
- `Documentation/m2481/README.zh-CN.txt` - detailed notes (Chinese)

## Building

Toolchain must be AOSP `clang-r487747c` (Clang 17.0.2); the kCFI hashes depend on it.

```sh
export CLANG_BIN=/path/to/clang-r487747c/bin
export STOCK_BOOT_PATH=/path/to/stock/boot.img   # not included
scripts/m2481/build_m2481_boot.sh
```

Environment variables: `KERNEL_DIR` (default: this tree), `WORK_DIR`, `CLANG_BIN`,
`STOCK_BOOT_PATH`, `OUT_BOOT_PATH`.

## License

Linux kernel changes are GPL-2.0-only (see `COPYING`). Based on AOSP `kernel/common`.
Flashing a custom kernel is at your own risk.