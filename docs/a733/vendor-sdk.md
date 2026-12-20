# Graperain GR-A733 SDK: what it contains and what it tells us

Reference material for another A733 board, downloaded on 2026-12-20 from a Sync.com share named "Allwinner A733". This page says what is in it, when to use it, and which facts it settled for the Orange Pi 4 Pro.

**It is not an Orange Pi SDK.** The GR-A733 is a Graperain module with a carrier board. The SoC, the PMIC family and the Allwinner BSP are the same; the pins, connectors, DRAM setup and device trees are not. Do not flash its images on an Orange Pi 4 Pro.

## Where it is

| Path in `~/code/a733-docs/` | Contents |
|---|---|
| `sync-a733/User Manual/` | Board manuals and module pin list (PDF, with `.txt` next to each) |
| `sync-a733/Design Reference/` | Module and carrier schematics (PDF + `.txt`, OrCAD), PCB, DXF, `A733_PINOUT_V0.92.xlsx` |
| `sync-a733/Tools and Drivers/` | PhoenixSuit 2.0.2, PhoenixCard 4.3.1, USB driver (all Windows) |
| `sync-a733/Image/` | Buildroot and Debian 11 images (`pro3`), Android 15 image (`pro2`), 7.5 GB. They are in Allwinner's `IMAGEWTY` format for PhoenixSuit and PhoenixCard, so `dd` to a card does not work |
| `sync-a733/Source Code/Linux Source Code/` | Linux SDK, 12 parts, 46 GB |
| `sync-a733/Source Code/Android Source Code/` | Readme and checksum list only. The Android 15 SDK (69 parts, 136 GB) was **not downloaded**, on purpose |
| `graperain-sdk/a733-linux/` | The useful parts of the Linux SDK, already extracted (see below) |
| `graperain-sdk/docs-txt/` | Searchable text of the 246 different PDFs in the SDK's `docs` folder |
| `sync-tools/` | The downloader and its logs |

A file that ends in `.part` is not finished. Run the same command again to resume; finished files are skipped:

```bash
cd ~/code/a733-docs/sync-tools
python3 -I syncget.py tree.json 1ceecc100 ~/code/a733-docs/sync-a733 'a733-linux\.tar' 24  # Linux SDK
python3 -I syncget.py tree.json 1ceecc100 ~/code/a733-docs/sync-a733 '^Image/' 16           # images
```

`tree.json` holds the key of the share. Treat it like the link itself.

Check the parts with `md5sum -c` before unpacking, and unpack only what you need. The vendor asks for 200 GB free for the Linux SDK and 400 GB for Android:

```bash
cd ~/code/a733-docs/sync-a733/"Source Code/Linux Source Code" && md5sum -c a733-linux.md5
cat a733-linux.tar.gz.* | tar -xzf - -C ~/code/a733-docs/graperain-sdk --exclude=.git 'a733-linux/<folder>'
```

All 12 Linux SDK parts match their MD5 sums, and the archive reads to the end without errors (checked 2026-12-20).

Extracted from the SDK:

| Folder in `graperain-sdk/a733-linux/` | Contents |
|---|---|
| `docs/` | Allwinner's own documents, mostly in Chinese: chip manuals, reference schematics, driver guides |
| `bsp/` | BSP drivers and SoC device trees |
| `device/config/chips/a733/` | Board device trees, DRAM settings and boot binaries for `pro2`, `pro3`, `evb1`, `cubie_a7a`, `cubie_a7z` |
| `brandy/` | U-Boot 2018 source, and the power-management firmware source (`arisc/ar100s`). **No boot0 source**: only the binaries and a DRAM library |
| `platform/` | User-space files for the GPU (X11 and Wayland, DDK 24.2@6603887), the NPU and the AIC8800 Wi-Fi |

The 6.6 kernel is extracted too, in `kernel/linux-6.6/` (do not run git inside it: its `.git` is broken links). Still only in the archive: the 5.10 and 5.15 kernels, Buildroot, Debian, Yocto, RTOS, and the video libraries.

## Newer Allwinner manuals

The SDK has newer versions than the ones in `a733-docs/`. Use these:

| Document | Old | New | Text file in `docs-txt/` |
|---|---|---|---|
| User Manual | V0.92 | **V1.00** (August 2025) | `A733_User Manual_V1.00.txt` |
| Datasheet | V0.93 | **V1.01** (December 2025) | `A733_Datasheet_V1.01.txt` |
| Pinout | V0.92 | **V1.01** | (xlsx) pin functions and ball map unchanged |
| AXP318W datasheet | none | **V1.0**, Chinese | `AXP318W_Datasheet_V1.0_cn.txt` |
| A733 hardware design guide | none | V0.9 draft, Chinese | `A733-硬件设计指南draft_V0.9.txt` |

The PDFs are in `graperain-sdk/a733-linux/docs/A733/Hardware硬件类文档/`.

What V1.00 of the manual changes for us: **the lowest CPU PLL frequency is now 650 MHz, not 480 MHz.** Lower CPU speeds need the P divider.

## Which vendor source to use

| | Orange Pi tree | Graperain SDK |
|---|---|---|
| Path | `orangepi-build/kernel/orange-pi-6.6-sun60iw2/bsp` | `a733-docs/graperain-sdk/a733-linux/bsp` |
| Date | 2026-09-17 (`2ac08e8c7`) | files dated 2025-11-21 |
| GPU driver | DDK 24.2@6603887 | DDK 24.2@6603887 |
| CPU PLL and main clock drivers | same | same |
| PCIe driver the board uses | `allwinner,sunxi-pcie-v300-rc` | same |
| Newer PCIe driver (`drivers/pci/controller/dwc/pcie-dw-sunxi.c`, `allwinner,sun60iw2-pcie`) | in the source, but not built and not used by Orange Pi's device trees | no |
| Random number generator driver (`drivers/ce/sunxi_trng`) | yes | no |

**Use the Orange Pi tree first: it is newer.** The Graperain SDK has no newer GPU driver. It is useful as a second opinion, and for its other boards: its README lists `cubie_a7a`, `cubie_a7z`, `pro2`, `pro3` and `evb1`.

## Facts it settled for the Orange Pi 4 Pro

Found by comparing the SDK source, the A733 manual and our [vendor image dump](../../../a733-docs/vendor-image-dump/README.md). The CPU clock fix and the voltage grade are confirmed on the board; the rest has not been tested on hardware.

### CPU clock: why mainline reports 1776 MHz

**Fixed on 2026-12-20** (kernel patches 0058 and 0059): the clocks now report 1014 MHz, and 1011 to 1012 MHz is measured. `ccu-sun60i-a733-cpupll.c` had two mistakes:

1. **Wrong parent list.** Register `0x101C` (and `0x201C`, `0x301C`) bits 26:24 select the CPU clock:

   | Value | Source |
   |---|---|
   | 0, 1, 2 | the slow clock. The vendor kernel lists it as the 26 MHz `dcxo`; the power firmware calls value 2 the 16 MHz RC oscillator |
   | 3 | the cluster's own PLL, divided by P |
   | 4 | peripheral PLL |
   | 5 | `pll-cpu-back` |

   The driver writes 3, which is right. Its parent list has only four entries, though, so Linux takes value 3 to mean `pll-cpu-back`.
2. **Wrong input clock.** The CPU PLLs run from the 26 MHz crystal (`dcxo`), not from `osc24M`. The manual lists 26 MHz as their reference clock (table 4-2), and the hardware design guide says the A733 supports only a 26 MHz crystal.

Together they give the wrong number: `pll-cpu-back` has N = 74, and 24 × 74 = 1776. The vendor kernel shows the same PLL at 26 × 74 = 1924 MHz. The measured rate of about 1010 MHz fits a cluster PLL at 26 × 39 = 1014 MHz.

What the fix does, except the last point, which matters only once the rate is changed:
- list six parents, in the order of the table
- use `dcxo` as the input of all four PLLs, in the driver and in the `ccu_cpupll` node
- add the P divider, bits 17:16 of the same register (1, 2 or 4)
- limit N to 26–86 (the vendor uses 84 for the little cores) and 49–96 (`pll-cpu-back`). These are the vendor driver's values for 26 MHz, and they respect the 650 MHz minimum. The vendor code sets `n.min` twice for `pll-cpu-back`; the second one is meant to be `n.max`
- below 676 MHz, keep the PLL up and use the P divider (416 MHz = 832 / 2)

### Chip voltage grade

The vendor kernel reads a fuse byte, maps it to a grade, and adds `26m-` to the name because of the crystal.

| | |
|---|---|
| Fuse | SID offset `0x24C`: bits 23:16, or bits 15:8 if those are zero |
| Mapping | `0x04` → `vf0400`, `0x05` → `vf0500`, `0x14` → `vf0401`, `0x15` → `vf0501`; full list in `vf_mapping_table` |
| Our chip | **`vf0500`**: the fuse reads `95 05 00 00` (read on the board on 2026-12-20; bits 23:16 are zero, bits 15:8 are `0x05`) |

This agrees with the vendor dump, where the vendor kernel ran the little cores at 950 mV.

Voltages for `26m-vf0500` and `26m-vf0401`, in mV:

| MHz | Little cores (cpu0–5, DCDC5) | Big cores (cpu6–7, DCDC3) |
|---|---|---|
| 416, 780, 1014, 1196, 1404 | 800 | 800 |
| 1508 | 820 | 800 |
| 1612 | 860 | 820 |
| 1716 | 900 | 850 |
| 1794 | 950 | 900 |
| 1898 | – | 940 |
| 1950 | – | 970 |
| 2002 | – | 1000 |

Read the fuse on every other board before using anything above 800 mV; the grade differs between chips. On the mainline kernel the SID driver already skips the first `0x200` bytes:

```bash
sudo od -A x -t x1 -j 0x4c -N 4 /sys/bus/nvmem/devices/sunxi-sid0/nvmem   # byte 3, or byte 2 if byte 3 is zero
```

### SD card at 1.8 V (UHS speeds)

**There is no switchable SD supply rail.** The chip switches port F between 3.3 V and 1.8 V itself, and both supplies stay on:

| | Orange Pi 4 Pro (vendor device tree) |
|---|---|
| 3.3 V | SWOUT2 (`dc1sw2`), also the card's own supply |
| 1.8 V | CLDO5 |
| Switch | `GPIO_POW_VAL_SET_CTL`, offset `0x70` of the main pin controller (`0x02000000`), bit 0: 1 = 3.3 V, 0 = 1.8 V |
| Modes | SDR50, DDR50, SDR104, up to 150 MHz |

The vendor kernel has two sets of SD pins, `power-source = <3300>` and `<1800>`, and changes between them when the card asks for 1.8 V. For the A733 it uses `sunxi_power_auto_switch_pf()` in the vendor `pinctrl-sunxi.c`: write bit 0 of `0x70`, wait until bit 10 of `GPIO_POW_VAL` (`0x48`) changes, then wait 10 µs.

Our 7.4 tree cannot do this yet. `sunxi-mmc` only accepts a `vqmmc` regulator, and the pin controller never writes `0x70`. One way is to expose the bit as a small 1.8/3.3 V regulator and use it as `vqmmc`.

Check two things on the board first:

- **Pin protection.** `GPIO_POW_MOD_SEL` (`0x40`) bits 11:10 set the voltage port F is protected for: `01` = automatic, `10` = 3.3 V (the reset value), `11` = 1.8 V. The vendor function does not touch it. With a fixed setting, never raise the port to 3.3 V while the protection is at 1.8 V.
- **Status bit polarity.** It depends on the chip revision. On revision B, bit 10 is 1 at 1.8 V, as manual V1.00 says (`10` = 3.3 V, `11` = 1.8 V in bits 11:10). On older chips it is 1 at 3.3 V. The vendor driver (`pinctrl-sun60iw2.c`) tells them apart by bits 2:0 of `0x03000024`: 1 means revision B. Read that register first; we have not read it on our board.

### FEL load address

Allwinner's own FEL loader (`fes1_sun60iw2p1.bin`) is built to run at **`0x48c00`**, and boot0 at `0x47000`. This fits our tests, where writing at `0x40000` and `0x48000` hung the boot ROM: it probably uses the SRAM below `0x48c00` while in FEL. Try `0x48c00` as the SPL address. The local `sunxi-tools` patch now uses `0x47000`, which is inside the suspect area. SRAM A2 ends at `0x73fff`, and the shared SRAM follows up to `0xf3fff`.

### USB 3, PWM and crypto

| Block | What the vendor source shows |
|---|---|
| DWC3 USB (`0x06a00000`) | The Orange Pi vendor device tree runs it in **host** mode, with USB 2 through the PHY at `0x06b00000` and USB 3 through **combo PHY 0** (`0x06c01000`). DisplayPort shares that PHY: with 4 DisplayPort lanes there is no USB 3, with 2 lanes both work. PCIe is on combo PHY 1. The chip can also send USB 3 through combo PHY 1. This controller cannot wake the board from sleep. |
| PWM (`0x02527000`, `0x02528000`) | Two controllers with 10 channels each, `allwinner,sunxi-pwm-v203`. Our 7.4 tree has only `pwm-sun4i`, with no match for this type, so a **driver** is needed as well as device tree nodes. |
| Crypto engine (`0x04603000`) | IRQs 168 and 169, five clocks. `sun8i-ce` in our 7.4 tree has no A523 or A733 entry. |

## Power rails

From the module schematic ("A733_STD_AXP318_LPDDR5_32X1", an Allwinner reference design). The last column is our vendor image dump.

| Rail | Reference design | Orange Pi 4 Pro |
|---|---|---|
| DCDC1 | 3.3 V I/O; feeds SWOUT1 and SWOUT2 | same, 3.3 V |
| DCDC2 | VDD-SYS, 0.8 V | NPU and HDMI, 0.8 V |
| DCDC3 | VDD-CPUB (big cores), 0.8–1.05 V | same (`cpu6`) |
| DCDC4 | VDD-GPU, 0.8–0.96 V | same (`1800000.gpu`) |
| DCDC5 | VDD-CPUL (little cores), 0.8–1.05 V | same (`cpu0`) |
| DCDC6, DCDC7 | DRAM | 0.56 V, 1.08 V |
| DCDC8 | 0.8, 1.2 or 1.8 V, set by a resistor | **different: 3.1 V** |
| DCDC9 | LDO input, 1.25 V | 1.24 V |

The schematic also lists 26 MHz as the default crystal, which agrees with what we read from the board.

## Boot media strap

On the reference design, the voltage on `BOOT-SEL-ADC` picks the boot order. The SD card (SMHC0) is always first. The Orange Pi schematic has a `BOOT-SEL-ADC` net too; check its resistors before relying on this table.

| Voltage | After the SD card |
|---|---|
| 0 mV | MLC NAND, SLC NAND |
| 163 mV | SLC NAND, MLC NAND |
| 325 mV | eMMC user area, then eMMC boot area |
| 505 mV | eMMC boot area, then eMMC user area |
| 736 mV | SPI0 NOR |
| 900 mV | SPI0 NAND |
| 1102 mV | SPI4 NOR (port I) |
| 1475 mV | SPI4 NAND (port I) |
| 1800 mV | UFS |

## Suspend

The power firmware source shows what happens in deep sleep: `brandy/arisc/ar100s/service/standby/standby-sun60iw2p1/plat_standby.c`. It parks the CPU clocks on the slow clock, stops all PLLs, and switches the rails off in a fixed order. Useful once we try suspend on mainline.

## Pinout V0.92

`A733_PINOUT_V0.92.xlsx` replaces V0.91. The pin functions and the ball map are unchanged. V0.92 adds second supply names (for example `VCC-PD/VCC-LVDS` and `VCC-PK/VCC-MCSI`) and changes six pull entries from `PU` to `PU/PD`.

## Building the SDK

The vendor supports Ubuntu 22.04. The commands are in `Readme.txt` next to the archives and were not run here.

| | Linux | Android 15 |
|---|---|---|
| Configure | `./build.sh config` → linux, buildroot or debian, a733, pro3, default, linux-6.6 | `source build/envsetup.sh`, `lunch a733_pro2_arm64-ap3a-userdebug` |
| Build | `./build.sh`, then `./build.sh pack` | `make -j24 -m ../android14 --dist` |
