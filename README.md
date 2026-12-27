# OpenWrt for the ZBT WE826-Q

Unofficial [OpenWrt](https://openwrt.org/) builds for the ZBT / Zbtlink **WE826-Q** and **WE826-Q-WD** 4G routers, which OpenWrt does not support yet.

GitHub Actions checks for new OpenWrt versions every day, applies the board patch in this repository, and publishes the result under [Releases](../../releases).

> [!WARNING]
> **Only for the Qualcomm QCA9531 model.** The WE826-T, WE826-WD and other MediaTek MT7620 versions look similar but need different firmware. Check with `cat /proc/cpuinfo` on the stock firmware before you start: it must say QCA9531 or QCA9533.

## Status

Tested on five WE826-Q-WD routers with OpenWrt 25.12.7. Later releases are built automatically and are **not** tested on hardware.

| Feature | Status |
|---|---|
| Install, reboot, saved settings | Works |
| 2.4 GHz Wi-Fi | Works |
| LAN ports 1-4 | Works |
| WAN port | Connects to a cable. Internet access through it is not tested yet |
| Quectel EC25 modem and its power control | Works. Going online with a SIM is not tested yet |
| Hardware watchdog | Works |
| Reset button | Works |
| LAN, WiFi and Internet lights | Works |

The "USB" light is driven by the modem and shows its network status, so OpenWrt cannot control it.

## Hardware

| | |
|---|---|
| SoC | Qualcomm Atheros QCA9531, 550 MHz |
| RAM / flash | 128 MB / 16 MB SPI NOR |
| Wi-Fi | 2.4 GHz 802.11b/g/n, 2x2 |
| Ethernet | 1 WAN + 4 LAN, 100 Mbit/s |
| Modem slot | Mini PCIe, USB only (tested with Quectel EC25-AF) |
| Bootloader | Breed 1.1 |

| GPIO | Function |
|---|---|
| 1 | Modem power, high = on |
| 2 | Watchdog, must be toggled |
| 4 | Internet light |
| 12 | WiFi light |
| 11, 14, 15, 16 | LAN1, LAN2, LAN3, LAN4 lights |
| 17 | Reset button |

## Back up the stock firmware first

The `art` partition holds the Wi-Fi calibration and MAC addresses of your own router and cannot be recreated. On the router:

```sh
cd /tmp
for n in 0 1 5 6; do dd if=/dev/mtd${n}ro of=/tmp/mtd$n.bin bs=64k; done
md5sum /tmp/mtd*.bin
```

Copy each file to your computer and check that the checksums match:

```sh
for n in 0 1 5 6; do ssh -oHostKeyAlgorithms=+ssh-rsa root@192.168.1.1 "cat /tmp/mtd$n.bin" > mtd$n.bin; done
md5sum mtd*.bin
cat mtd0.bin mtd1.bin mtd6.bin mtd5.bin > full-16MB.bin
```

`full-16MB.bin` must be exactly 16777216 bytes. `mtd6.bin` can contain passwords, so keep these files private.

## Install

No soldering, serial adapter or opening the case. The router's bootloader, Breed, has a web page for this. It is in Chinese, so the labels are translated here.

1. Download the `squashfs-sysupgrade.bin` file from [Releases](../../releases).
2. Connect your computer to a LAN port.
3. Hold the reset button while plugging in the power. Release it after 5 to 10 seconds.
4. Open `http://192.168.1.1`. **Continue only if the page says "Breed Web".**
5. Open **固件更新** (firmware update) and stay on the **常规固件** (regular firmware) tab.
6. Next to **固件** (firmware), choose the file. **Leave Bootloader and ART unticked.**
7. Set **闪存布局** (flash layout) to **TP-LINK**. This is a format, not a brand.
8. Tick **自动重启** (reboot automatically) and click **上传** (upload).
9. Check the file name, size and MD5 on the next page, then click **更新** (update). Do not cut the power.

After about five minutes, open `http://192.168.1.1`. There is no password and Wi-Fi is off, so set a password first.

Do not install from the stock firmware's own upgrade page. It writes to a different address and the router will not boot until you recover it with Breed.

### Upgrade

Use **System > Backup / Flash Firmware** with a newer `squashfs-sysupgrade.bin`.

### Try a build without installing it

`initramfs-kernel.bin` runs from memory only. Serve it from your computer with `python3 -m http.server 8000`, open Breed as above, run `telnet 192.168.1.1`, and enter:

```
wget 0x84000000 http://YOUR-COMPUTER-IP:8000/initramfs-kernel.bin
boot mem 0x84000000
```

Unplug the router to go back to the installed firmware. Do not use the reset button or the upgrade page while testing this way.

## Recovery

If the router does not start, open Breed again and repeat the install. To restore the stock firmware, use the **编程器固件** (full flash) tab with your own `full-16MB.bin`, and tick **保留现有 Bootloader** and **保留现有 ART** (keep existing bootloader and ART). Restoring stock this way has not been tested yet. Never use another router's backup.

## Building it yourself

Fork this repository and run **Actions > Build OpenWrt for ZBT WE826-Q**. Enter a tag such as `v25.12.7`, or leave the box empty to build every version that has no release yet.

To bake in your own first-boot settings, use a **private** repository and add them as `first-boot.sh`. The workflow refuses to build personal settings in a public repository.

---

Not affiliated with OpenWrt or Zbtlink. Use at your own risk.
