# 🔬 Xiaomi Router BE5000 (RD18 / RD11) – Hardware & Driver Analysis from Stock Firmware

> **Analysis Date:** November 28, 2026  
> **Source Firmware:** Xiaomi Stock XiaoQiang (Linux kernel 5.4.55, BusyBox 1.25.1)  
> **Archived Knowledge Artifacts:** `stock_knowledge/` (decompiled DTS, kernel modules, wireless profiles)  
> **Hardware Status:** U-Boot 2014.04-rc1 unlocked (`uart_en=1`, `ssh_en=1`, `bootdelay=5`), full 128 MB NAND flash backup archived.  
> 🇨🇿 *Czech translation available at [docs/cz/STOCK_HARDWARE_AND_DRIVER_ANALYSIS.md](docs/cz/STOCK_HARDWARE_AND_DRIVER_ANALYSIS.md).*

---

## 1. SoC Architecture & Memory Mapping (Device Tree)

The central processor is the **Airoha / EcoNet EN7523 / AN7563PT** (Dual-core ARM Cortex-A7 @ 800 MHz, 32-bit armv7l execution mode).

### Memory Map & Reserved Regions (FDT)
* **Total System RAM:** 512 MiB DDR3 (`reg = <0x80000000 0x40000000>` mapped to 1 GB address space).
* **ARM Trusted Firmware (ATF BL31):**
  * Address: `0x80000000` (length `0x40000` = 256 KiB).
  * Compatibility: `econet,ecnt-atf-reserved-memory`.
* **NPU Binary Engine (Hardware Flow / QDMA firmware):**
  * Address: `0x84000000` (length `0x100000` = 1 MiB).
  * Compatibility: `npu_binary@84000000`.
* **Ramoops (Kernel Crashdump Persistent Console):**
  * Address: `0x84100000` (length `0x100000` = 1 MiB).
  * Compatibility: `ramoops`.
* **Kernel Execution Base:** `0x81800000` (U-Boot `loadaddr`).

### Peripheral Buses & Controllers (RBUS / SRAM / SCU)
* **RBUS Controller:** `0x1fa00000` (length `0x1000`).
* **SRAM Pools:**
  * `0x1fa40000` (32 KiB)
  * `0x08000000` (256 KiB)
  * `0x1efc0000` (256 KiB)
  * `0x1e880000` (256 KiB)
  * `0x1fbe3000` (512 B)
* **SCU (System Control Unit):** `0x1fb00000`, `0x1fa20000`, `0x1fa2ff30`.
* **Hardware EIP93 Crypto Accelerator:** `0x1fb70000` (compatible with `airoha,airoha-eip93`).
* **TRNG (True Random Number Generator):** `0x1faa1000`.

---

## 2. Hardware Network & Wi-Fi Offloading (WED / HW_NAT / QDMA)

The Xiaomi BE5000 implements full hardware acceleration combining the **Airoha Frame Engine**, **MediaTek WED (Wireless Ethernet Dispatcher)**, and **HW NAT (Flow Offload Engine)**.

### A. MediaTek WED (Wireless Ethernet Dispatcher)
Two WED instances are declared in the DTS for direct zero-copy DMA routing between the Wi-Fi PCIe bus and Ethernet switch cores:
* **WED 1:** `0x1fa02000` (length `0xb00`), compatible `en751221,wed`.
* **WED 2:** `0x1fa03000` (length `0xb00`), compatible `en751221,wed2`.
* **WDMA (Wireless DMA):** `0x1fa06000` and `0x1fa06400`.
* **WED Test:** `0x1fa02b00` and `0x1fa03b00`.

### B. Hardware NAT (`hw_nat.ko`) & Acceleration Registers
Detailed in `/lib/miwifi/arch/lib_arch_accel.sh`:
* **Module Loading:** `insmod /lib/modules/hw_nat.ko FOE_NUM=8` (Flow Offload Engine with 8k entries).
* **UDP Fragment Acceleration:** `/proc/tc3162/hwnat_ip_fragment` (`1` = enabled).
* **Flow Entry Aging:** `hw_nat -U 25 25 5 15` (TCP bind, UDP bind, Fin, Non-bind intervals in seconds).
* **Wi-Fi RX RRO (Reordering Offload) Mode:**
  * `mwctl wl0 set rro_bypass=0` -> Reordering hardware offload **active** (delivers peak throughput with zero CPU overhead).
* **IPv6 Hardware NAT (NAT66):**
  * `regs w 1fb50014 0x2c`
  * `echo 1 > /proc/tc3162/hwnat_nat66_enable`

---

## 3. Network Ports & Physical Layer (PHY) Architecture

The router features 4 physical RJ45 ports:
* **3× 1 Gbps LAN Ports:** Managed by the integrated MediaTek MT7530 gigabit switch.
  * LAN1 = `eth0.3` (Switch port 3)
  * LAN2 = `eth0.2` (Switch port 2)
  * LAN3 = `eth0.1` (Switch port 1)
* **1× 2.5 Gbps WAN/LAN Port:**
  * Physical Transceiver: **Airoha EN8811HN (2.5G Base-T PHY)** connected via dedicated SerDes and MDIO bus (`airoha,arht-mdio`).
  * Network Interface: `eth0.10` (aliased to `ae_wan` / `Lan4` in vendor OS).
  * Kernel Drivers: `air_en8811h.ko`, `8811_bbu_api.ko`, `ae_wan.ko`.
  * Diagnostic Nodes in procfs:
    * `/proc/tc3162/en8811_speed_mode` (Auto, 100Mbps, 1Gbps, 2.5Gbps, restartAN)
    * `/proc/tc3162/en8811_link_st` (reports real-time link status)

---

## 4. Wireless Architecture (MediaTek MT7992 Wi-Fi 7)

Extracted from `/etc/wireless/mediatek/mt7992.5040.*.dat`:

### 5 GHz Radio (`mt7992.5040.b1.dat` – interface `wl0`)
* **Chipset:** MediaTek MT7992 DBDC
* **MIMO Configuration:** **3T3R (3 Tx, 3 Rx streams)**
  * `EHT_ApTxNss=3;3;3;3`
  * `EHT_ApRxNss=3;3;3;3`
* **Bandwidth:** **160 MHz** (`VHT_BW=2`, `EHT_ApBw=3`)
* **Wireless Standard:** Wi-Fi 7 (802.11be / `WirelessMode=23`)
* **Modulation:** 4096-QAM
* **Theoretical Maximum Link Rate (PHY):**
  * 2T2R 160 MHz 4096-QAM = 2,882 Mbps
  * **3T3R 160 MHz 4096-QAM = 4,323 Mbps**

### 2.4 GHz Radio (`mt7992.5040.b0.dat` – interface `wl1`)
* **MIMO Configuration:** **2T2R (2 Tx, 2 Rx streams)**
  * `EHT_ApTxNss=2;2;2;2`
  * `EHT_ApRxNss=2;2;2;2`
* **Bandwidth:** **40 MHz** (`HT_BW=1`, `EHT_ApBw=1`)
* **Wireless Standard:** Wi-Fi 7 (802.11be / `WirelessMode=22`)
* **Theoretical Maximum Link Rate (PHY):**
  * 2T2R 40 MHz 4096-QAM = **688 Mbps**

### BE5000 Aggregate Theoretical Bandwidth:
$$4\,323 \text{ Mbps (5 GHz 3T3R)} + 688 \text{ Mbps (2.4 GHz 2T2R)} = \mathbf{5\,011 \text{ Mbps}} \approx \mathbf{BE5000}$$

---

## 5. Factory Flash Partition Layout (128 MB SPI-NAND)

Partition table extracted from stock FDT (`fixed-partitions`):

| Partition | Label | Start Offset | Length | Description |
|---|---|---|---|---|
| `mtd0` | **BL2 / Preloader** | `0x00000000` | 512 KiB (`0x80000`) | Initial ROM bootloader |
| `mtd1` | **FIP / U-Boot** | `0x00080000` | 512 KiB (`0x80000`) | BL31 + U-Boot 2014.04-rc1 |
| `mtd2` | **u-boot-env** | `0x00100000` | 512 KiB (`0x80000`) | U-Boot environment variables |
| `mtd3` | **factory** | `0x00180000` | 4 MiB (`0x400000`) | Wi-Fi EEPROM calibration (MT7992 EEPROM) |
| `mtd4` | **bdata** | `0x00580000` | 256 KiB (`0x40000`) | S/N, hardware revision, CountryCode, MAC addresses |
| `mtd5` | **crash / dump** | `0x005c0000` | 256 KiB (`0x40000`) | Kernel panic persistent log |
| `mtd6/7/8` | **firmware / sys1** | `0x00600000` | 36 MiB (`0x2400000`) | Kernel FIT (mtd7) + RootFS SquashFS (mtd8) |
| `mtd9/10/11`| **firmware2 / sys2** | `0x02a00000` | 36 MiB (`0x2400000`) | Secondary A/B dual-boot bank |
| `mtd12` | **overlay / data** | `0x04e00000` | 32 MiB (`0x2000000`) | Writable configuration storage |
| `mtd13` | **user-reserved** | `0x06e00000` | 4 MiB (`0x400000`) | Reserved trailing space |
