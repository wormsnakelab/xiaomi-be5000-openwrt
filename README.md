# Xiaomi Router BE5000 (RD18 / RD11) – OpenWrt Wi-Fi 7 & 2.5G Dumb AP

[![OpenWrt Version](https://img.shields.io/badge/OpenWrt-SNAPSHOT%20(Linux%206.18.64)-blue.svg)](https://openwrt.org/)
[![Wi-Fi 7 EHT160](https://img.shields.io/badge/Wi--Fi%207-802.11be%20EHT160-success.svg)](#)
[![Ethernet Speed](https://img.shields.io/badge/Ethernet-2.5%20Gbps%20Line--Rate-orange.svg)](#)
[![Main Developer](https://img.shields.io/badge/Port%20Author-%40pabragin-brightgreen.svg)](https://github.com/pabragin/xiaomi-be5000-openwrt)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> 🇨🇿 **Česká verze:** Kompletního českého průvodce naleznete v [docs/cz/README.md](docs/cz/README.md).

Comprehensive guide for unlocking, backing up factory calibration, recovering via U-Boot Web Failsafe, and configuring the **Xiaomi Router BE5000 (Model: RD18 / RD11)** as a ultra-fast **2.5G Wi-Fi 7 Transparent Dumb AP** running vanilla upstream **OpenWrt**.

---

## 🌟 Acknowledgments & Credits

> [!IMPORTANT]
> **Special Thanks to Pavel Bragin ([@pabragin](https://github.com/pabragin)):**  
> This project and all successful validation results are built on top of the pioneering work of developer **Pavel Bragin**, author of the upstream port [pabragin/xiaomi-be5000-openwrt](https://github.com/pabragin/xiaomi-be5000-openwrt).  
> Pavel created the U-Boot bootloader with built-in Web Failsafe recovery, installation scripts that safely preserve factory EEPROM calibration, partition layouts, and a dedicated kmod package repository for kernel 6.18.64.  
> **Without his outstanding engineering, running OpenWrt on this router would not be possible. Thank you!**

---

## 📋 Hardware Specifications

| Component | Specification |
|---|---|
| **Model** | Xiaomi Router BE5000 (Model `RD18` on back label, commonly referred to as `RD11`) |
| **SoC** | **Airoha AN7563PT** (Dual-core ARM Cortex-A7 @ 800 MHz) |
| **System Memory (RAM)** | 512 MiB DDR3 @ 1866 MHz |
| **Storage (SPI-NAND)** | **128 MiB ESMT F50L1G41LB** (tested & verified: 0 bad blocks, full UBI support) / Winbond W25N01KV |
| **Ethernet Ports** | **1× 2.5 GbE WAN/LAN** (Airoha EN8811HN PHY) + **3× 1 GbE LAN** (MediaTek MT7530 switch) |
| **Wi-Fi 7 Subsystem** | MediaTek MT7991AV + MT7992 (4096-QAM, EHT160, MLO support) |
| **Antenna Configuration** | 5× internal high-gain antennas: **3T3R 5GHz EHT160 (up to 4,323 Mbps)** + **2T2R 2.4GHz (up to 688 Mbps)** = **~5,011 Mbps aggregate** |
| **Serial Console (UART)** | 3-pin pads along bottom PCB edge: **`RX` \| `GND` \| `TX`** (3.3V TTL, 115200 8N1, do NOT connect VCC) |
| **Bootloader** | U-Boot 2026.01 with integrated HTTP Web Failsafe recovery console at `http://192.168.1.1/` |

---

## 🚀 Real-World Benchmarks

### 1. Wi-Fi 7 (802.11be) Client Benchmark (Intel BE200, 160 MHz EHT160)
Benchmarked using a dedicated Windows 11 client (`DESKTOP-U6SN69V`) equipped with an **Intel Wi-Fi 7 BE200** adapter (link rate **2,882.3 Mbps**, signal strength -32 dBm) against a local LibreSpeed multi-stream server connected directly to the router's 2.5 Gbps port:

![Wi-Fi 7 Speedtest Result](assets/speedtest_result.png)

* **Peak Download:** **`2,067.44 Mbps` (2.07 Gbps)** – broken the 2 Gbps barrier over the air in a standard browser session!
* **Peak Upload:** **`1,399.89 Mbps` (1.40 Gbps)**
* **Latency (Ping):** **1 ms**
* **Jitter:** **0.12 ms to 0.30 ms** (exceptionally smooth radio transmission with zero micro-stutter)

#### Benchmark Test Run Summary:
| Run & Timestamp | Download | Upload | Ping | Jitter | Test ID |
|---|---|---|---|---|---|
| **Peak Download (22:57:31)** | **`2,067.44 Mbps` (2.07 Gbps)** | `965.31 Mbps` | **1 ms** | **0.30 ms** | `01M8J2KNMM4HAM0BKJC6R93PHZ` |
| **Run 3 (22:54:27)** | **`2,046.43 Mbps` (2.05 Gbps)** | `984.23 Mbps` | **1 ms** | **0.27 ms** | `01M8J2E1KQ2XJ95Q9XN4MZ2TTD` |
| **Peak Upload (22:33:57)** | **`1,860.91 Mbps` (1.86 Gbps)** | **`1,399.89 Mbps` (1.40 Gbps)** | **1 ms** | **0.12 ms** | `01M8J18H4M2KPD5STJA4RHS4GX` |
| **Run 1 (22:26:05)** | `1,830.15 Mbps` (1.83 Gbps) | `1,153.20 Mbps` | **1 ms** | **0.88 ms** | `01M8J0T48VVYFA3DHJ0QKPEZR9` |
| **Run 4 (22:57:13)** | `1,562.15 Mbps` (1.56 Gbps) | `1,008.87 Mbps` | **1 ms** | **0.31 ms** | `01M8J2K3PKT3P65K0WRZZZPKFJ` |

### 2. Wi-Fi 6 Client Benchmark (Intel AX200, 160 MHz HE160)
Benchmarked via iPerf3 from a workshop test rig (link rate 2,401.9 Mbps):
* **Upload:** Average **1,520 Mbps (1.52 Gbps)**, peak **1,620 Mbps**, 1.77 GB transferred in 10 s without packet loss.
* **Download:** Average **1,460 Mbps (1.46 Gbps)**, peak **1,510 Mbps**, only 7 retransmissions out of 1.71 GB transferred.

### 3. Thermal Performance & CPU Overhead
* **CPU Utilization:** `load average: 0.03, 0.03, 0.00` – thanks to hardware NPU / WED flow offloading, the Cortex-A7 CPU remains virtually idle even during sustained ~2 Gbps transfers.
* **Operating Temperature:** Passively cooled SoC and radios stabilize at **~69 °C**.
* **Cold Boot Time:** From plugging in the 12V adapter to full OpenWrt readiness (`procd ready`): **26.93 seconds**.

---

## 🔌 Serial Console (UART Pinout) & Teardown Gallery

A USB-TTL serial converter (e.g. FTDI FT232RL) configured for **3.3V logic level** is required for initial bootloader unlocking and recovery.

* **Location:** Located along the bottom edge of the PCB after removing the bottom cover.
* **Pinout (left to right, with rear LAN ports facing away):**
  1. **Pin 1:** `RX` (connect to adapter `TX`)
  2. **Pin 2:** `GND` (connect to adapter `GND`)
  3. **Pin 3:** `TX` (connect to adapter `RX`)
  * *(NEVER connect VCC!)*
* **Testpoint GPIO 0:** For stopping the BootROM if needed, located on the top side of the PCB:  
  ![GPIO 0 Location](assets/gpio0-location.jpg)

### 📸 Teardown & Hardware Gallery

All photos have been sanitized: personal markings, serial numbers, barcodes, and MAC addresses have been blurred, and EXIF metadata removed:

| Preview | Step & Description | Asset Path |
|:---:|---|---|
| <img src="assets/gallery/01_xiaomi_be5000_front.jpg" width="280"> | **1. Enclosure:** Xiaomi Router BE5000 front view with 5 unfolded antennas | `assets/gallery/01_xiaomi_be5000_front.jpg` |
| <img src="assets/gallery/02_xiaomi_be5000_bottom_label.jpg" width="280"> | **2. Label:** Model `RD18`, 12V ⎓ 1A, CMIIT ID *(S/N & MAC redacted)* | `assets/gallery/02_xiaomi_be5000_bottom_label.jpg` |
| <img src="assets/gallery/03_xiaomi_be5000_disassembly_case.jpg" width="280"> | **3. Case Opening:** Releasing bottom case retaining clips with a plastic prying tool | `assets/gallery/03_xiaomi_be5000_disassembly_case.jpg` |
| <img src="assets/gallery/04_xiaomi_be5000_antenna_masts.jpg" width="280"> | **4. Internal Chassis:** Internal antenna mast routing and internal frame clips | `assets/gallery/04_xiaomi_be5000_antenna_masts.jpg` |
| <img src="assets/gallery/05_xiaomi_be5000_pcb_overview.jpg" width="280"> | **5. Main PCB Overview:** Heatsink, RF shielding cans, IPEX antenna feeds, and soldered UART leads | `assets/gallery/05_xiaomi_be5000_pcb_overview.jpg` |
| <img src="assets/gallery/06_xiaomi_be5000_uart_soldering_macro.jpg" width="280"> | **6. UART Macro:** Macro shot of soldered `TX`, `GND`, and `RX` pads on the PCB edge | `assets/gallery/06_xiaomi_be5000_uart_soldering_macro.jpg` |
| <img src="assets/gallery/07_xiaomi_be5000_ftdi_3v3_connection.jpg" width="280"> | **7. Host Connection:** Red FTDI YP-05 USB-TTL serial adapter set to safe 3.3V | `assets/gallery/07_xiaomi_be5000_ftdi_3v3_connection.jpg` |

---

## 🛠️ Step-by-Step OpenWrt Installation Guide

### Step 1: Unlock Console in Stock U-Boot
1. Connect UART (115200 8N1) and power on the router.
2. Send `Enter` / spacebar repeatedly to halt autoboot at the `ECNT>` prompt.
3. Make console and boot parameters persistent:
   ```text
   setenv boot_wait on
   setenv bootdelay 5
   setenv uart_en 1
   setenv ssh_en 1
   saveenv
   boot
   ```

### Step 2: Backup MT7992 EEPROM Calibration & Write New Bootloader
In the factory XiaoQiang OS (via Dropbear SSH shell):
```sh
# 1. Backup calibration from mtd3 and write into Block 2 of mtd1
sh /tmp/be5000-install.sh calibration

# 2. Write Pavel's U-Boot Web Failsafe bootloader into mtd0
BE5000_NAND_OK=1 sh /tmp/be5000-install.sh bootloader /tmp/be5000-bootloader-w25n01kv.bin

# 3. Reboot into the new bootloader
reboot
```

### Step 3: Flash OpenWrt via U-Boot Web Failsafe
Upon reboot, the new U-Boot automatically enters HTTP Web Failsafe recovery mode:
1. Connect an Ethernet cable from your PC to router port `LAN1`. Set your PC's IP to `192.168.1.2` (netmask `255.255.255.0`).
2. Open your browser and navigate to **`http://192.168.1.1/`**.
3. Select the sysupgrade image: `openwrt-airoha-an7563-xiaomi_be5000-squashfs-sysupgrade.bin`.
4. Click **Upgrade**. The bootloader erases the `firmware` partition, flashes the SquashFS kernel and rootfs, and reboots automatically into clean OpenWrt.

---

## ⚙️ Configuration: 2.5G Ultra-Fast Dumb AP (L2 Bridge)

If you use this router as a high-speed transparent Wi-Fi 7 access point (all IP addresses assigned by your primary gateway router, e.g. OPNsense / MikroTik):

```sh
# 1. Bridge the 2.5G port (eth1) and 1G ports (lan1-lan3) into a single br-lan
uci set network.@device[0].ports="lan1 lan2 lan3 eth1"

# 2. Set static IP and gateway (adjust to match your subnet)
uci set network.lan.proto="static"
uci set network.lan.ipaddr="10.0.0.89/24"
uci set network.lan.gateway="10.0.0.138"
uci set network.lan.dns="10.0.0.138"
uci -q delete network.wan
uci -q delete network.wan6

# 3. Strictly disable DHCP, DNS, and Firewall (prevent rogue LAN services)
uci set dhcp.lan.ignore="1"
uci -q delete dhcp.lan.ra
uci -q delete dhcp.lan.dhcpv4
uci -q delete dhcp.lan.dhcpv6
uci commit

/etc/init.d/odhcpd disable && /etc/init.d/odhcpd stop
/etc/init.d/dnsmasq disable && /etc/init.d/dnsmasq stop
/etc/init.d/firewall disable && /etc/init.d/firewall stop

# 4. Set LuCI WebGUI language to English
uci set luci.main.lang="en"
uci set luci.languages.en="English"
uci -q delete luci.languages.fr
uci commit luci

/etc/init.d/rpcd restart && /etc/init.d/uhttpd restart
```

---

## 📦 Package Management (APK Tools 3.0.5)

This build uses the modern OpenWrt `apk` package manager with access to **over 10,200 packages**, including the matching kmod repository for kernel `6.18.64`:
```sh
# Update package lists
apk update

# Install popular utilities (74.6 MB free on /overlay)
apk add iperf3 htop tcpdump
```

---

## 📄 License & AI Assistance Notice

This project documentation and configuration files are distributed under the **MIT License**.  
Laboratory testing, verification benchmarks, flash recovery, and documentation were performed in the **wormsnakelab** homelab with engineering assistance from **Google DeepMind Antigravity AI**.  
All credit for the OpenWrt port and bootloader development belongs to **Pavel Bragin ([@pabragin](https://github.com/pabragin))**.
