> 🇬🇧 **English version:** For the primary English documentation, please visit [../../README.md](../../README.md).

﻿# Xiaomi Router BE5000 (RD11) – OpenWrt Wi-Fi 7 & 2.5G Dumb AP

[![OpenWrt Version](https://img.shields.io/badge/OpenWrt-SNAPSHOT%20(Linux%206.18.64)-blue.svg)](https://openwrt.org/)
[![Wi-Fi 7 EHT160](https://img.shields.io/badge/Wi--Fi%207-802.11be%20EHT160-success.svg)](#)
[![Ethernet Speed](https://img.shields.io/badge/Ethernet-2.5%20Gbps%20Line--Rate-orange.svg)](#)
[![Main Developer](https://img.shields.io/badge/Port%20Author-%40pabragin-brightgreen.svg)](https://github.com/pabragin/xiaomi-be5000-openwrt)

Komplexní průvodce instalací, odemčením, zálohováním továrního firmware, obnovou přes U-Boot Web Failsafe a konfigurací routeru **Xiaomi Router BE5000 (Model: RD11)** jako transparentního vysokorychlostního **2.5G Wi-Fi 7 Hloupého AP (Dumb AP)** pod čistým systémem **OpenWrt**.

---

## 🌟 Acknowledgments & Credits / Poděkování autorovi

> [!IMPORTANT]
> **Huge Thanks to Pavel Bragin ([@pabragin](https://github.com/pabragin)):**  
> Tento projekt a úspěšné nasazení stojí na skvělé práci vývojáře **Pavla Bragina**, autora původního portu [pabragin/xiaomi-be5000-openwrt](https://github.com/pabragin/xiaomi-be5000-openwrt).  
> Pavel připravil zavaděč U-Boot s webovou záchrannou konzolí (Web Failsafe), instalační skripty zachovávající kalibraci EEPROM, rozvržení oddílů a dedikovaný repozitář balíčků pro jádro 6.18.64.  
> **Bez jeho práce by tento router nebyl tam, kde je dnes. Děkujeme!**

---

## 📋 Hardwarová specifikace (Hardware Specs)

| Parametr | Specifikace |
|---|---|
| **Model** | Xiaomi Router BE5000 (RD11 / bílé věžové šasi) |
| **Procesor (SoC)** | **Airoha AN7563PT** (Dual-core ARM Cortex-A7 @ 800 MHz) |
| **Operační paměť (RAM)** | 512 MiB DDR3 @ 1866 MHz |
| **Úložiště (SPI-NAND)** | **128 MiB ESMT F50L1G41LB** (ověřeno: 0 bad blocks, plná podpora) / Winbond W25N01KV |
| **Síťové porty** | **1× 2.5 GbE WAN/LAN** (Airoha EN8811HN PHY) + **3× 1 GbE LAN** (MediaTek MT7530 switch) |
| **Wi-Fi 7 subsystém** | MediaTek MT7991AV + MT7992 (4096-QAM, EHT160, MLO) |
| **Konfigurace antén** | 5× interní antény: **3T3R 5GHz EHT160 (až 4 323 Mb/s)** + **2T2R 2.4GHz (až 688 Mb/s)** = **~5 011 Mb/s (BE5000)** |
| **Sériová konzole (UART)** | 3-pin na spodní hraně PCB: **`RX` \| `GND` \| `TX`** (3.3V TTL, 115200 8N1, VCC nezapojovat!) |
| **Bootloader** | U-Boot 2026.01 s integrovanou webovou záchrannou konzolí Web Failsafe na `http://192.168.1.1/` |

---

## 🚀 Reálné naměřené výsledky (Real-World Benchmarks)

### 1. Wi-Fi 7 (802.11be) Client Benchmark (Intel BE200, 160 MHz EHT160)
Testováno z klientského PC (`DESKTOP-U6SN69V`) s adaptérem **Intel Wi-Fi 7 BE200** (linková rychlost **2 882,3 Mb/s**, signál -32 dBm) proti lokálnímu LibreSpeed serveru připojenému přímo do 2.5G WAN portu Xiaomi:

![Wi-Fi 7 Speedtest Result](../../assets/speedtest_result.png)

* **Absolutní špička Download:** **`2 067,44 Mbit/s` (2,07 Gbit/s)** – prolomena hranice 2 Gbit/s vzduchem přímo v prohlížeči!
* **Absolutní špička Upload:** **`1 399,89 Mbit/s` (1,40 Gbit/s)**
* **Odezva (Ping):** **1 ms**
* **Stabilita (Jitter):** **0,12 až 0,30 ms** (extrémně vyrovnaný rádiový přenos bez mikrozáseků)

#### Přehled jednotlivých měření přes Wi-Fi 7:
| Měření a čas | Download (Mb/s) | Upload (Mb/s) | Ping | Jitter | ID záznamu |
|---|---|---|---|---|---|
| **Špička Download (22:57:31)** | **`2 067,44` (2,07 Gbps)** | `965,31` | **1 ms** | **0,30 ms** | `01M8J2KNMM4HAM0BKJC6R93PHZ` |
| **Běh 3 (22:54:27)** | **`2 046,43` (2,05 Gbps)** | `984,23` | **1 ms** | **0,27 ms** | `01M8J2E1KQ2XJ95Q9XN4MZ2TTD` |
| **Špička Upload (22:33:57)** | **`1 860,91` (1,86 Gbps)** | **`1 399,89` (1,40 Gbps)** | **1 ms** | **0,12 ms** | `01M8J18H4M2KPD5STJA4RHS4GX` |
| **Běh 1 (22:26:05)** | `1 830,15` (1,83 Gbps) | `1 153,20` | **1 ms** | **0,88 ms** | `01M8J0T48VVYFA3DHJ0QKPEZR9` |
| **Běh 4 (22:57:13)** | `1 562,15` (1,56 Gbps) | `1 008,87` | **1 ms** | **0,31 ms** | `01M8J2K3PKT3P65K0WRZZZPKFJ` |

### 2. Wi-Fi 6 Client Benchmark (Intel AX200, 160 MHz HE160)
Testováno přes iPerf3 z dílenského PC (linková rychlost 2 401,9 Mb/s):
* **Upload:** Průměr **1 520 Mb/s (1,52 Gbps)**, špička **1 620 Mb/s**, 1,77 GB dat za 10 s bez ztráty paketů.
* **Download:** Průměr **1 460 Mb/s (1,46 Gbps)**, špička **1 510 Mb/s**, pouze 7 retransmisí z 1,71 GB dat.

### 3. Zátěž a teploty (Thermal & CPU Load)
* **Zátěž procesoru:** `load average: 0.03, 0.03, 0.00` – díky hardwarové akceleraci NPU/WED je CPU Cortex-A7 při 1.8 Gbps přenosu téměř nevytížené.
* **Provozní teplota:** Ustálená teplota pasivně chlazeného SoC a rádií je **~69 °C**.
* **Doba studeného startu (Cold Boot):** Od zapojení do zásuvky po plný náběh OpenWrt (`procd ready`) za **26,93 sekundy**.

---

## 🔌 Zapojení sériové konzole a Teardown (UART & Hardware Gallery)

Pro první instalaci a odemčení U-Bootu je vyžadován USB-TTL převodník (např. FTDI FT232RL) přepnutý na logickou úroveň **3.3V**.

* **Umístění:** Na spodní hraně základní desky (po sejmutí spodního krytu).
* **Pinout (zleva doprava, LAN porty směřují dozadu):**
  1. **Pin 1:** `RX` (připojit k `TX` převodníku)
  2. **Pin 2:** `GND` (připojit k `GND` převodníku)
  3. **Pin 3:** `TX` (připojit k `RX` převodníku)
  * *(VCC nikdy nezapojovat!)*
* **Testpoint GPIO 0:** V případě nutnosti nouzového zastavení BootROM se nachází na horní straně PCB:  
  ![GPIO 0 Location](../../assets/gpio0-location.jpg)

### 📸 Fotodokumentace postupu a rozebrání (Hardware Teardown)

Všechny fotografie v galerii byly pečlivě vybrány, vyčištěny od EXIF metadat a citlivé výrobní údaje (S/N, MAC, čárové kódy) byly bezpečně anonymizovány:

| Náhled | Popis kroku | Soubor |
|:---:|---|---|
| <img src="../../assets/gallery/01_xiaomi_be5000_front.jpg" width="280"> | **1. Celkový pohled:** Xiaomi Router BE5000 s rozloženými 5 anténami | `../../assets/gallery/01_xiaomi_be5000_front.jpg` |
| <img src="../../assets/gallery/02_xiaomi_be5000_bottom_label.jpg" width="280"> | **2. Výrobní štítek:** Model `RD18`, 12V/1A, CMIIT ID *(S/N & MAC bezpečně začerněny/rozostřeny)* | `../../assets/gallery/02_xiaomi_be5000_bottom_label.jpg` |
| <img src="../../assets/gallery/03_xiaomi_be5000_disassembly_case.jpg" width="280"> | **3. Demontáž spodního krytu:** Uvolnění západek spodního víka plastovým nástrojem | `../../assets/gallery/03_xiaomi_be5000_disassembly_case.jpg` |
| <img src="../../assets/gallery/04_xiaomi_be5000_antenna_masts.jpg" width="280"> | **4. Vnitřní šasi & antény:** Uspořádání anténních sloupků a vodicích prvků | `../../assets/gallery/04_xiaomi_be5000_antenna_masts.jpg` |
| <img src="../../assets/gallery/05_xiaomi_be5000_pcb_overview.jpg" width="280"> | **5. Přehled PCB desky:** RF stínění, chladič procesoru, anténní kabely a vyvedený UART | `../../assets/gallery/05_xiaomi_be5000_pcb_overview.jpg` |
| <img src="../../assets/gallery/06_xiaomi_be5000_uart_soldering_macro.jpg" width="280"> | **6. Makro pájení UART:** Detailní pohled na plošky `TX`, `GND` a `RX` s připájenými vodiči | `../../assets/gallery/06_xiaomi_be5000_uart_soldering_macro.jpg` |
| <img src="../../assets/gallery/07_xiaomi_be5000_ftdi_3v3_connection.jpg" width="280"> | **7. Připojení k PC:** USB-TTL adaptér FTDI YP-05 s propojkou 3.3V | `../../assets/gallery/07_xiaomi_be5000_ftdi_3v3_connection.jpg` |

---

## 🛠️ Postup instalace OpenWrt

### Krok 1: Odemčení konzole v továrním U-Bootu
1. Připojte UART (115200 8N1) a zapněte router.
2. V terminálu posílejte klávesu `Enter` / mezerník pro zastavení autobootu v `ECNT>`.
3. Nastavte trvalé odemčení U-Boot parametrů:
   ```text
   setenv boot_wait on
   setenv bootdelay 5
   setenv uart_en 1
   setenv ssh_en 1
   saveenv
   boot
   ```

### Krok 2: Záloha MT7992 EEPROM kalibrace a zápis nového zavaděče
V továrním systému XiaoQiang (po spuštění Dropbear SSH serveru):
```sh
# 1. Záloha a zápis kalibrace do bloku 2 mtd1
sh /tmp/be5000-install.sh calibration

# 2. Zápis U-Bootu s Web Failsafe do mtd0
BE5000_NAND_OK=1 sh /tmp/be5000-install.sh bootloader /tmp/be5000-bootloader-w25n01kv.bin

# 3. Restart do nového zavaděče
reboot
```

### Krok 3: Nahrání OpenWrt přes U-Boot Web Failsafe
Po restartu nový U-Boot automaticky spustí webovou záchrannou konzoli:
1. Propojte počítač kabelem do portu LAN1 a nastavte statickou IP `192.168.1.2` (maska `255.255.255.0`).
2. Otevřete v prohlížeči **`http://192.168.1.1/`**.
3. Nahrajte instalační obraz: `openwrt-airoha-an7563-xiaomi_be5000-squashfs-sysupgrade.bin`.
4. Klikněte na **Upgrade**. Zavaděč vymaže oddíl `firmware`, naprogramuje nový kernel i rootfs a router automaticky restartuje do čistého OpenWrt.

---

## ⚙️ Konfigurace: Super-rychlé 2.5G Hloupé AP (Dumb AP)

Pokud chcete router využívat v domácí síti jako transparentní L2 přístupový bod (všechna zařízení dostávají IP adresy z hlavního routeru, např. OPNsense / Mikrotik):

```sh
# 1. Sloučení 2.5G portu (eth1) a 1G portů (lan1-3) do společného bridge br-lan
uci set network.@device[0].ports="lan1 lan2 lan3 eth1"

# 2. Statická IP adresa a brána (upravte dle vaší sítě)
uci set network.lan.proto="static"
uci set network.lan.ipaddr="10.0.0.89/24"
uci set network.lan.gateway="10.0.0.138"
uci set network.lan.dns="10.0.0.138"
uci -q delete network.wan
uci -q delete network.wan6

# 3. Striktní vypnutí DHCP, DNS a Firewallu (zamezení rogue konfliktům v LAN)
uci set dhcp.lan.ignore="1"
uci -q delete dhcp.lan.ra
uci -q delete dhcp.lan.dhcpv4
uci -q delete dhcp.lan.dhcpv6
uci commit

/etc/init.d/odhcpd disable && /etc/init.d/odhcpd stop
/etc/init.d/dnsmasq disable && /etc/init.d/dnsmasq stop
/etc/init.d/firewall disable && /etc/init.d/firewall stop

# 4. Výchozí jazyk rozhraní LuCI (angličtina)
uci set luci.main.lang="en"
uci set luci.languages.en="English"
uci -q delete luci.languages.fr
uci commit luci

/etc/init.d/rpcd restart && /etc/init.d/uhttpd restart
```

---

## 📦 Balíčkovací systém (APK Tools 3.0.5)

Tento build obsahuje moderní balíčkovací systém `apk` s přístupem k **více než 10 200 balíčkům** včetně oficiálního repozitáře modulů pro jádro `6.18.64`:
```sh
# Aktualizace katalogu balíčků
apk update

# Instalace oblíbených nástrojů (volných 74,6 MB na /overlay)
apk add iperf3 htop tcpdump
```

---

## 📄 Licence a Prohlášení o asistenci AI

Tento repozitář je zveřejněn pod licencí **MIT**.  
Výzkum, verifikace měření, obnova flash paměti a technická dokumentace vznikly v testovací laboratoři **wormsnakelab** za asistence AI agenta **Google DeepMind Antigravity**.  
Veškeré uznání za vývoj portu a U-Boot zavaděče patří autorovi **Pavlu Braginovi ([@pabragin](https://github.com/pabragin))**.
