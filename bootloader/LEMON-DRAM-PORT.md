# Lemon TV MINI DRAM port — research notes

Status: **source mapping only; not a validated boot configuration**.

Target firmware evidence
------------------------

The extracted Lemon firmware identifies the active Boot0 DRAM profile as:

| Field | Firmware value | Interpretation |
|---|---:|---|
| `dram_clk` | `720` | 720 MHz |
| `dram_type` | `7` | LPDDR3, according to Boot0's own type legend |
| `dram_dx_odt` | `0x06060606` | DX ODT |
| `dram_dx_dri` | `0x0d0d0d0d` | DX drive strength |
| `dram_ca_dri` | `0x00000d0d` | CA drive strength |
| `dram_odt_en` | `1` | Vendor ODT flag |
| `dram_para1` | `0x30fa` | Meaning not yet mapped to mainline fields |
| `dram_para2` | `0x0000` | Meaning not yet mapped to mainline fields |
| `dram_tpr0` | `0` | Vendor timing parameter |
| `dram_tpr1` | `0` | Vendor timing parameter |
| `dram_tpr2` | `0` | Vendor timing parameter |
| `dram_tpr3` | `0` | Vendor timing parameter |
| `dram_tpr6` | `0x2fa88080` | Vendor timing parameter |
| `dram_tpr10` | `0x002f3359` | Vendor timing parameter |
| `dram_tpr11` | `0xaa889967` | Vendor timing parameter |
| `dram_tpr12` | `0xeeee8979` | Vendor timing parameter |
| `dram_tpr13` | `0x00080060` | Vendor timing parameter |

The same active profile is present in the extracted `sys_config.fex`. This is strong evidence for the firmware's intended setup, but does not independently identify the physical RAM package.

Mainline U-Boot mapping
-----------------------

The H616 DRAM driver represents its parameters with `struct dram_para`:

- `clk`, `type`, `dx_odt`, `dx_dri`, `ca_dri`, `odt_en`
- `tpr0`, `tpr2`, `tpr6`, `tpr10`, `tpr11`, `tpr12`

This is only a partial match to the vendor Boot0 table. In particular:

- Vendor `tpr1`, `tpr3`, and `tpr13` have no direct fields in this upstream structure.
- Vendor MR0–MR3 values are not represented as fields in this structure; the upstream H616 driver currently issues fixed LPDDR3 mode-register commands.
- `dram_para1` and `dram_para2` have not yet been decoded into the driver's geometry/rank autodetection model.
- The vendor ODT flag (`1`) must not be confused with the Eros/Tanix `0x9988eeee` value used in the existing community profile. The driver consumes this field in its timing logic; its semantics need to be checked against the exact U-Boot revision before setting it.

Therefore, do **not** copy the Lemon numbers into a defconfig mechanically yet. A correct port requires understanding which vendor fields affect the same hardware registers and which are handled differently by mainline.

Version constraint
------------------

The existing project notes that U-Boot v2025.10 and older have an LPDDR3 TPR6 parsing bug, fixed upstream by commit `5a24cc074` ("fix LPDDR3 TPR6 parsing"). Any Lemon build must use a revision containing that fix.

Existing community profile (reference only)
-------------------------------------------

The Eros/Tanix-derived profile is LPDDR3 but is not the Lemon profile:

- 600 MHz (the Eros board is reported unstable at 720 MHz)
- CA DRI `0x1919`
- ODT `0x9988eeee`
- TPR6 `0x2fb08080`
- TPR10 `0x402f4469`
- TPR11 `0x0e0f0d0d`
- TPR12 `0x11131213`

It is useful as a known mainline LPDDR3 reference, not as a drop-in configuration for Lemon.

Next engineering steps
----------------------

1. Decode the vendor Boot0/DRAM parameter semantics against the matching Allwinner BSP sources or register writes.
2. Compare the resulting register-level setup with the current mainline H616 LPDDR3 driver.
3. Identify the actual RAM geometry (bus width, rows, columns, ranks) from a reliable source.
4. Add a dedicated Lemon board defconfig and DTB only after the mapping is complete.
5. Build and inspect artifacts offline. Do not write them to the device until a safe recovery path and a non-destructive test route are established.

No bootloader binary in this branch is approved for flashing.
