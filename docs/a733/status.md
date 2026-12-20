# Orange Pi 4 Pro (A733) mainline status and next steps

State on 2026-11-19, from the hardware test suite (`tests/run-on-board.sh` in `orangepi4pro-linux`: 33 passed, 0 failed, 2 skipped, 4 gaps) and from manual tests on one 12 GB board running Armbian trixie `edge` with kernel 7.4.0-rc3, on the A/B SD image.

Updated on 2026-12-20 with facts from vendor source and documents, not from new board tests: CPU clock, voltage grade, PWM, crypto engine and DWC3. Details are in [vendor-sdk.md](vendor-sdk.md).

Also on 2026-12-20: card detect now works, and a freshly flashed basic image (no desktop) booted to the first-login prompt, after its device tree file was corrected on the card. The test suite has not been run again since.

This page is the working list: pick the next task from [Next steps](#next-steps), and move items between the tables as they change.

## Done and verified

| Area | Status | How it was verified |
|---|---|---|
| Kernel and boot | Mainline 7.4-rc3 boots through the vendor boot0 and U-Boot; all 8 cores online, no crashes | Test suite |
| A/B updates and rollback | A bad kernel, a panicking kernel and a good kernel each behave correctly: fall back, fall back, promote | Tested on the board |
| SD card | Btrfs root filesystem; write and read-back passes; 12 MB/s read | Test suite |
| SD card detect | PF6 as `cd-gpios`, high when a card is in. Needs the pinctrl interrupt bank fix (patch 0055) | Boots from the card without the old CPU0 hang (2026-12-20). Inserting and removing a card is not tested |
| NVMe over PCIe | Link up, 596 MB/s read | Test suite |
| SPI-NOR flash | DMA at 50 MHz, 16 MB reads identical twice; kept read-only | Test suite |
| Ethernet | YT8531, MAC stays the same across boots, no packet errors | Test suite, at 100 Mb/s only |
| Wi-Fi | AIC8800, connected on 5 GHz, scan finds networks | Test suite |
| Bluetooth | Starts reliably at boot, scan receives advertisements | Test suite |
| HDMI | Driver and DRM device load; 1920x1080@60 with a framebuffer console | Test suite; picture checked by eye earlier |
| USB host | 2 root hubs; the white ports go through the onboard hub | Test suite |
| USB gadget (blue port) | Network link (NCM) and serial console (ACM) to the PC; SSH at `10.55.0.1` | Tested from the PC |
| Thermal | 5 sensors: big cores, little cores, GPU, NPU, DDR | Test suite |
| PMIC, regulators, RTC, ADC | AXP318W bound, regulators, RTC and ADC work | Test suite |
| Fastboot | Runs in vendor U-Boot (`fastboot`, no arguments) over the blue port; `getvar` answers | Tested from the PC |
| FEL | Entered from U-Boot with `efex`; `sunxi-fel ver`, `readl`, `sid` and `wdreset` work with the local A733 patch | Tested from the PC |

## Can be done: the way to do it is known

| Item | What it needs |
|---|---|
| **CPU frequency scaling** (test suite gap) | Fix the CPU clock driver (two known mistakes, see [vendor-sdk.md](vendor-sdk.md#cpu-clock-why-mainline-reports-1776-mhz)), then add frequencies from the 26 MHz voltage table. Little cores are on DCDC5, big cores on DCDC3. Start with the 800 mV levels: up to 1404 MHz on both clusters for our chip's grade, once the fuse confirms it. Until then, stop at 1014 MHz. Test through trial slots. |
| PWM (test suite gap) | A driver for the `sunxi-pwm-v203` controller (the 7.4 tree has only `pwm-sun4i`, which does not match it), then the device tree nodes |
| Hardware random number generator (test suite gap) | Add A733 support to `sun8i-ce` (the 7.4 tree has no A523 or A733 entry), then the device tree node. The Orange Pi BSP has a vendor driver to compare with (`drivers/ce/sunxi_trng`) |
| SD card insert and remove test | Boot from NVMe, then insert and remove a card and watch the `cd` line in `/proc/interrupts`. Do not remove the card the system runs from |
| Pin voltage detection | Mainline `04b93ac5f082` sets every A733 pin bank to automatic voltage detection. It overlaps our patch 0025, so replace that patch and test it on its own |
| Gigabit Ethernet test | A gigabit switch or a direct cable to the PC (the current router offers 10/100 only) |
| USB storage test (skipped) | A USB drive in a white port |
| SD UHS speeds | Driver work: the chip itself switches port F between 3.3 V and 1.8 V (one register bit), there is no switchable rail. See [vendor-sdk.md](vendor-sdk.md#sd-card-at-18-v-uhs-speeds). SD now runs at 3.3 V, 50 MHz |
| USB 3 speed | USB 3 support for combo PHY 0, which the DWC3 uses on the vendor kernel |
| Bluetooth pairing and audio | Test with a real device |
| Mainline U-Boot | Build `dlan17/u-boot` branch `allwinner/A733/next` with the TF-A branch `A733` (`PLAT=sun60i_a733`) |
| Loading U-Boot over FEL | Mainline U-Boot first, then test `sunxi-fel spl` and `uboot` |
| SPI-NOR writing | Allow writes (read-only on purpose); mostly needed for booting from flash |
| Gadget in the image, `opi-test` fallback to `10.55.0.1` | Small packaging changes |
| Device tree cleanup | Move the Ethernet, SD and PMIC fixes from the SD dts into the board dts; the NVMe board dts still has the PA14 reset and no PMIC node |
| Series cleanup | Remove the early-boot debug patches (0015–0017) |
| Upstreaming | Clean up and send the patches: kernel, `sunxi-tools` (local branch `a733-fel`), the Armbian PR |

## Not known how it works yet

| Item | What is unclear |
|---|---|
| Chip voltage grade | The vendor dump points to `vf0500` or `vf0401`, which share one CPU table. The fuse itself is not read yet, so nothing above 800 mV is safe. How to read it: [vendor-sdk.md](vendor-sdk.md#chip-voltage-grade) |
| DWC3 USB controller | Which connector it drives. The vendor kernel runs it as a USB 3 host through combo PHY 0. Also unclear: how to run it next to the blue port's MUSB, since they share a reset. Disabled for now |
| Blue-port power | Whether the board can push 5 V to the PC by another path; not measured |
| FEL memory map | Which SRAM the boot ROM uses in FEL. Writing at `0x40000` and `0x48000` hung it; only `0xef000` is confirmed safe. Allwinner's own FEL loader runs at `0x48c00`, so try that next ([vendor-sdk.md](vendor-sdk.md#fel-load-address)) |
| Kernel booted from the U-Boot prompt | It hangs early (the "S2" marker); the same kernel boots from the boot script |
| GPU | `powervr.ko` hangs the board on probe; disabled. The GPU power domain and the block at `0x1880000` work, but reading the GPU registers at `0x1800000` hangs the bus. Best guess, not verified: the vendor BL31 leaves the GPU open to secure access only. [armbian/build#11572](https://github.com/armbian/build/pull/11572) uses a TF-A that opens it, with a kernel branch (`jernejsk/linux-1`, `a733-display-wip`) on which the GPU is reported to work |
| Video decoding, NPU, camera, DSI | Work only with vendor drivers; unclear how much the mainline Cedrus and other drivers would cover |
| Audio (HDMI audio, I2S, codec) | Never tested |
| Suspend and resume | Never tested |
| eMMC socket | Never tested; unclear what is wired |

## Next steps

In order:

1. **CPU frequency scaling.** Fix the parent list and input clock in `ccu-sun60i-a733-cpupll.c` and check that it reports about 1014 MHz, read the voltage-grade fuse, then enable the 800 mV frequencies through a trial slot.
2. **Mainline U-Boot over FEL.** Build `dlan17/u-boot` with TF-A, or the U-Boot and TF-A from armbian/build#11572 (it has an `orangepi_4_pro_defconfig`), and boot it with `sunxi-fel` from the PC, without touching the SD card. This also tests the GPU guess above.
3. **Missing drivers.** PWM and the crypto engine (random number generator). Both need driver work, not only device tree nodes.
4. **Quick tests needing hardware.** Gigabit Ethernet, USB storage, Bluetooth pairing, audio.
5. **Cleanup and upstreaming.** Device tree and series cleanup, then send the patches.

## Reference

- Vendor CPU voltage table: `dts/sun60iw2p1-cpu-vf.dtsi` in [jonas5/Allwinner-A733-kernel](https://github.com/jonas5/Allwinner-A733-kernel). That repo runs a 6.18 kernel with the Allwinner vendor driver tree, not mainline drivers, but its tables and board data are useful.
- Second vendor SDK (Graperain GR-A733), with newer Allwinner manuals (User Manual V1.00, Datasheet V1.01, AXP318W), the CPU voltage table, power rails and boot straps: [vendor-sdk.md](vendor-sdk.md).
- How the port was built and the bring-up history: [mainline.md](mainline.md).
