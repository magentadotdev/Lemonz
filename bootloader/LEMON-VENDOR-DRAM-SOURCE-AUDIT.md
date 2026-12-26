# Lemon TV MINI — vendor DRAM source audit

Status: **source audit completed; no validated Lemon U-Boot configuration or bootable image**.

## Files retrieved from the user's LeMore repository

The original firmware extraction is available and readable from `magentadotdev/LeMore`:

- `Lemon_extract/boot0_sdcard.fex` (retrieved as base64; Git blob SHA `f7a0687fc5e3128f698a6231cda0068680972c56`)
- `Lemon_extract/sys_config.fex`
- `Lemon_extract/boot_package.fex`
- `Lemon_extract/u-boot.fex`
- `Lemon_extract/toc0.fex`, `toc1.fex`
- `Lemon_extract/boot0_hex.txt`, `boot0_hexter.txt`

The active `[dram_para]` in `sys_config.fex` matches the Boot0 profile already decoded: 720 MHz, type 7 (the Boot0 legend says LPDDR3), DX ODT `0x06060606`, DX drive `0x0d0d0d0d`, CA drive `0x0d0d`, ODT flag 1, `para1=0x30fa`, `para2=0`, MR0–MR3 `0, 0xc3, 6, 1`, TPR0–3 zero, TPR6 `0x2fa88080`, TPR10 `0x002f3359`, TPR11 `0xaa889967`, TPR12 `0xeeee8979`, TPR13 `0x80060`. `select_mode=0` means the default profile is selected, not the alternate DDR3/DDR4 profiles.

## Newly found Allwinner BSP source

GitHub search found a public Allwinner BSP tree for the same silicon family: [CrealityTech/sonic_pad_os](https://github.com/CrealityTech/sonic_pad_os/tree/7f37a7fbf4ad59907034715e3d967b9177de1cd4/lichee/brandy-2.0).

Relevant files were fetched and inspected:

- [sun50iw9p1 SPL config](https://github.com/CrealityTech/sonic_pad_os/blob/7f37a7fbf4ad59907034715e3d967b9177de1cd4/lichee/brandy-2.0/spl/include/configs/sun50iw9p1.h)
- [vendor DRAM parameter structure](https://github.com/CrealityTech/sonic_pad_os/blob/7f37a7fbf4ad59907034715e3d967b9177de1cd4/lichee/brandy-2.0/spl/include/arch/dram_v1.h)
- [Boot0 entry point](https://github.com/CrealityTech/sonic_pad_os/blob/7f37a7fbf4ad59907034715e3d967b9177de1cd4/lichee/brandy-2.0/spl/nboot/main/boot0_main.c)
- [U-Boot 2018.07 defconfig](https://github.com/CrealityTech/sonic_pad_os/blob/7f37a7fbf4ad59907034715e3d967b9177de1cd4/lichee/brandy-2.0/u-boot-2018/configs/sun50iw9p1_defconfig)

Important findings:

1. Allwinner Boot0 calls `init_DRAM(0, BT0_head.prvt_head.dram_para)` **before** it loads and jumps to U-Boot proper. This confirms DRAM is initialised in Boot0, not in the 2018.07 U-Boot proper.
2. The public BSP contains the declaration of `init_DRAM()` and the `dram_para_t` structure, but not the implementation of `init_DRAM()`. The actual controller initialisation routine is therefore not available in this source tree; it remains in a prebuilt/proprietary component.
3. The BSP's older `dram_para_t` has 24 named words: clock, type, ZQ, ODT, para1/2, MR0–3 and TPR0–13. The Lemon Boot0 profile has a newer/different layout including DX ODT/drive/CA-drive fields. Do not treat the old structure as a byte-for-byte decoder for this Lemon Boot0.
4. The BSP header reserves RTC general-purpose slots for DRAM para1, para2 and TPR13 (`RTC_DRAM_PARA1=13`, `RTC_DRAM_PARA2=14`, `RTC_DRAM_TPR13=15`). This is evidence that TPR13 and control fields have special retention handling in that BSP; it is not proof of their exact meaning in the Lemon firmware revision.
5. The public BSP does not provide a complete source implementation to compile into a replacement Boot0. Rebuilding the vendor Boot0 from this tree is not currently possible from the checked-in source alone.

## Mainline U-Boot comparison

The Lemonz project uses the mainline H616-family SPL DRAM driver. The exact upstream revision used by the Eros build is documented as U-Boot commit `c267fa81` (2027.01-rc1). Its files were fetched:

- [H616 DRAM driver at c267fa81](https://github.com/u-boot/u-boot/blob/c267fa81/arch/arm/mach-sunxi/dram_sun50i_h616.c)
- [H616 DRAM parameter structure at c267fa81](https://github.com/u-boot/u-boot/blob/c267fa81/arch/arm/include/asm/arch-sunxi/dram_sun50i_h616.h)
- [Tanix TX1 LPDDR3 reference defconfig](https://github.com/u-boot/u-boot/blob/c267fa81/configs/tanix_tx1_defconfig)

Mainline's `struct dram_para` accepts only: clock, type, DX ODT, DX drive, CA drive, ODT value, TPR0, TPR2, TPR6, TPR10, TPR11 and TPR12. It has no direct fields for Lemon's MR0–MR3, TPR1, TPR3 or TPR13. The driver hardcodes LPDDR3 mode-register command values based on TPR2 bit 8; it does not simply pass through the Lemon MR values. The H616 driver also autodetects rank/width/geometry, whereas the old vendor `dram_para1/2` fields are not directly represented in its structure.

Specific Lemon values that can be mechanically mapped into mainline's structure are therefore only a subset. That is not enough to claim equivalence. In particular, do not assume the vendor ODT flag `1` is interchangeable with the Tanix/Eros `0x9988eeee` value: mainline uses the ODT field in its optional bit-delay compensation path, and the semantics depend on TPR10 flags.

The existing Eros/Tanix profile is not a Lemon profile. It uses 600 MHz, a different CA drive value, different TPR6/10/11/12 values, and an ODT value of `0x9988eeee`. Do not copy it to Lemon.

## Build attempt

A local U-Boot clone was attempted in the isolated container, but the container cannot resolve `github.com` (DNS/network unavailable). No AArch64 cross-compiler or `dtc` was present in the container. Therefore a local U-Boot build could not be started. No package was installed and no target device was touched.

## Engineering conclusion / next gate

The source retrieval and audit are complete. A safe next step is **not** to emit a guessed 720 MHz configuration. We need one of:

- the exact Allwinner DRAM initialisation implementation matching this Boot0 revision (including any source/library used to produce the encrypted Boot0), or
- a verified UART Boot0 log plus physical RAM chip marking / known-good board geometry, followed by a carefully controlled comparison of mainline's initialisation sequence against the vendor Boot0 binary.

Until then, keep all changes offline. No bootloader binary from this branch is approved for flashing, and no existing Android/eMMC install procedure should be run on this box.
