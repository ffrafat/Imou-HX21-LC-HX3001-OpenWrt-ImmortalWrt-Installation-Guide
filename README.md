# ⚙️ ImmortalWrt Installation Guide for Imou HX21 / LC-HX3001 (Filogic 820)

**Tested Device:** Imou HX21 (Global version of LC-HX3001)  
**Platform:** MediaTek Filogic 820 (MT7981B)  
**Firmware:** ImmortalWrt 24.10.4 (r33602-e717d133ed6d)  
**Author:** Rafat + Apex Advisor  
**Last Updated:** Nov 2025  

---

## 🧭 1  Overview
This guide shows how to install **ImmortalWrt** (an OpenWrt-derived firmware) on the **Imou HX21 / LC-HX3001** router.  
The steps are field-tested and validated with checksum verification to ensure data integrity and safe flashing.

---

## ⚙️ 2  Hardware Specs

| Component | Description |
|:--|:--|
| **CPU** | MediaTek MT7981B (Filogic 820, Dual Core 1.3 GHz) |
| **RAM** | 256 MB DDR |
| **Flash** | 128 MB NAND |
| **Wi-Fi** | AX3000 (2×2 2.4 GHz + 2×2 5 GHz 160 MHz) |
| **UART Interface** | TX, RX, GND pads on PCB (115200 8N1) |
| **Bootloader** | U-Boot 2023.10 (Imou, upgradable to ImmortalWrt U-Boot) |

---

## 🧰 3  Requirements

- 🪟 Windows 10/11 PC (or Linux equivalent)
- 🧠 ESP32 Dev Module (or CP2102 USB-to-UART adapter)
- 💬 PuTTY / Tera Term (for serial console)
- 📦 Tftpd64 (for TFTP server)
- 📂 WinSCP or `scp` (for file transfer)
- 🔽 Download these files from [ImmortalWrt Downloads](https://downloads.immortalwrt.org/releases/24.10.4/targets/mediatek/filogic/):

  ```
  immortalwrt-24.10.4-mediatek-filogic-imou_lc-hx3001-bl31-uboot.fip
  immortalwrt-24.10.4-mediatek-filogic-imou_lc-hx3001-preloader.bin
  immortalwrt-24.10.4-mediatek-filogic-imou_lc-hx3001-initramfs-recovery.itb
  immortalwrt-24.10.4-mediatek-filogic-imou_lc-hx3001-squashfs-sysupgrade.itb
  ```

---

## 🔌 4  UART Connection

1. **Identify Pins** on PCB (TX, RX, GND).  
2. **Wire ESP32 (EN → GND)** as USB-to-UART bridge:  
   - Router TX → ESP32 RX0  
   - Router RX → ESP32 TX0  
   - Router GND → ESP32 GND  
3. Open **PuTTY** at `115200 8N1`, no flow control.  
4. Power on router → boot log should appear.  

---

## 🔓 5  Enable SSH on Stock Firmware

The stock Imou firmware includes Dropbear but no init scripts.  
Run Dropbear manually to open SSH access:

```bash
dropbear -p 22
passwd    # optional, sets root password
```

Then connect from your PC:
```bash
ssh root@192.168.10.1
```

---

## 💾 6  Full Partition Backup (Highly Recommended)

List partitions:
```bash
cat /proc/mtd
```

Example:
```
mtd1: 00100000 "BL2"
mtd2: 00080000 "u-boot-env"
mtd3: 00200000 "Factory"
mtd4: 00200000 "FIP"
mtd5: 07280000 "ubi"
```

### 🔸 Small Partitions
```bash
dd if=/dev/mtd1 of=/tmp/BL2_backup.bin bs=1M count=1
dd if=/dev/mtd2 of=/tmp/u-bootenv_backup.bin bs=512K count=1
dd if=/dev/mtd3 of=/tmp/factory_backup.bin bs=2M count=1
dd if=/dev/mtd4 of=/tmp/FIP_backup.bin bs=2M count=1
```

### 🔸 Large UBI Partition (Chunked Dump)
The UBI partition (~115 MB) is too large for SCP or plain `cat`.  
Use chunked SSH streaming (10 MB blocks):

```powershell
# Windows PowerShell example
for /L %i in (0,10,115) do ssh root@192.168.10.1 "dd if=/dev/mtd5 bs=1M skip=%i count=10" >> ubi_backup.bin
```

**Verify MD5:**
```bash
# on router
dd if=/dev/mtd5 bs=1M count=115 | md5sum
# on PC
certutil -hashfile ubi_backup.bin MD5
```
Both must match exactly.  

---

## 🔧 7  Flash Bootloader (FIP + Preloader)

1. Upload `bl31-uboot.fip` to `/tmp/` then:
   ```bash
   mtd write /tmp/immortalwrt-24.10.4-mediatek-filogic-imou_lc-hx3001-bl31-uboot.fip FIP
   sync
   ```
2. Configure TFTP server:  
   - Directory: `C:\TFTP`  
   - Server IP: `192.168.1.254`
3. Place and rename files (if needed) to match U-Boot requests.  
4. Reboot → press a key → U-Boot menu → select:
   ```
   8. Load BL2 preloader via TFTP then write to NAND
   ```
5. Confirm successful transfer in Tftpd64 log.  

---

## 🧠 8  Boot ImmortalWrt Initramfs (Recovery)

1. Keep TFTP server running with:  
   `immortalwrt-mediatek-filogic-imou_lc-hx3001-initramfs-recovery.itb`
2. From U-Boot menu choose:
   ```
   2. Boot system via TFTP
   ```
3. Wait for kernel to boot → you should see:  
   ```
   root@ImmortalWrt:~#
   ```

---

## 🔩 9  Flash Permanent Firmware (Sysupgrade)

1. Upload `squashfs-sysupgrade.itb` to `/tmp/`.  
2. Flash to NAND:
   ```bash
   sysupgrade /tmp/immortalwrt-24.10.4-mediatek-filogic-imou_lc-hx3001-squashfs-sysupgrade.itb
   ```
3. Output should end with:
   ```
   Cannot save config while running from ramdisk
   Commencing upgrade. Closing all shells.
   ```
4. Router reboots automatically — don’t interrupt power.  

---

## 🚀 10  First Boot on ImmortalWrt

1. Set PC IP: `192.168.1.10`.  
2. Access router:  
   - 🌐 Web UI → `http://192.168.1.1`  
   - 🔑 SSH → `ssh root@192.168.1.1` (no password)
3. Enable persistent SSH:
   ```bash
   /etc/init.d/dropbear enable
   /etc/init.d/dropbear restart
   ```
4. Verify storage:
   ```bash
   df -h
   cat /proc/mtd
   ```

---

## 🧩 11  Post-Install Fixes

If `opkg update` fails with JSON error:

```bash
date -s "2025-11-01 21:30:00"
ping -c3 8.8.8.8
/etc/init.d/sysntpd restart
opkg update
```

---

## 🧱 12  Recovery and Failsafe

- Enter U-Boot menu → power on with UART connected.  
- Options:
  - `4. Boot recovery system from NAND` – use your flashed initramfs image.
  - `6. Load recovery system via TFTP then write to NAND` – reflash if bricked.  
- You can also restore backups with `mtk_uartboot` if bootloader is intact.

---

## 🧾 13  Verification Summary

| Partition | MD5 Checksum | Verified |
|:--|:--|:--|
| BL2 | `1a72e99c0621bbe4a9a563d77eecbd8d` | ✅ |
| u-boot-env | `38eb11b49b828dc070270680a8a37845` | ✅ |
| Factory | `844059803847decd995b7ec6bded79ea` | ✅ |
| FIP | `864f3d950439d0a4fbcbe26b783d4620` | ✅ |
| UBI | `a9c438b507d6dc92aec80de11ca878bd` | ✅ |

---

## 🙌 14  Credits

- 🧑‍🔬 **Rafat** – Hardware access, UART mods & testing  
- 💡 **ImmortalWrt Community** – Firmware builds & docs  
- 🤖 **Apex Advisor (GPT-5)** – Process validation & documentation  

---

> ⚠️ **Disclaimer:**  
> Flashing custom firmware can brick your device if interrupted.  
> Follow steps exactly and back up all partitions before writing to NAND.

---

⭐ **If this guide helped you, star the repo and share it to help others revive their Imou HX21 routers!** ⭐
