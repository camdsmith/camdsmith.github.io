---
title: "Root Password Left in a Comment — a No-Name WiFi Range Extender"
description: "A generic, unbranded WiFi range extender from AliExpress ships its root shell password sitting in a plaintext comment inside /etc/passwd — no cracking required, just cat the file."
date: 2026-07-12 12:00:00 +1000
categories: [Security Research, Hardware]
tags: [firmware, iot, embedded, reverse-engineering, mips, realtek]
mermaid: true
author: "Cameron Smith"
image:
  path: /assets/img/posts/wifi-range-extender/blog/aliexpress-listing.png
  alt: "AliExpress listing photo advertising this range extender as WiFi 6, dual-band, 300M"
---

I recently found that AliExpress had a WiFi range extender listed as "WiFi 6" and rated for 300M, going for $2 delivered as a first-purchase discount. No branding anywhere on the box or the unit itself, just a sticker on the back with basic configuration info about the device.

What was actually running inside told a different story. The only WiFi radio I could find on the board is a single 2.4GHz 802.11n chip — no 5GHz hardware in sight, running on what looks like a Linux kernel from 2009. And the root password isn't even hashed-and-hidden the way it's supposed to be: it's sitting in a comment, in plaintext, in `/etc/passwd`, right next to the hash it belongs to.

This post is a short one: cheap, no-name IoT hardware like this often ships with manufacturing and dev leftovers still baked in, and this device is as clean an example of that as I've come across. Here's how it was found.

## Table of Contents

1. [Attack Path Overview](#1-attack-path-overview)
2. [Reconnaissance](#2-reconnaissance)
3. [Device Teardown & Chip Identification](#3-device-teardown--chip-identification)
   - [3.1 Physical Teardown](#31-physical-teardown)
   - [3.2 PCB Overview](#32-pcb-overview)
   - [3.3 Front of Board](#33-front-of-board)
   - [3.4 Rear of Board](#34-rear-of-board)
   - [3.5 Chip Identification](#35-chip-identification)
4. [Firmware Extraction](#4-firmware-extraction)
   - [4.1 Reading the Flash](#41-reading-the-flash)
   - [4.2 Unpacking with Binwalk](#42-unpacking-with-binwalk)
5. [Finding the Backdoor — Root Password in `/etc/passwd`](#5-finding-the-backdoor--root-password-in-etcpasswd)
6. [Gaining Root Shell](#6-gaining-root-shell)
7. [Summary](#7-summary)
8. [Appendix](#8-appendix)
   - [8.1 Mitigations](#81-mitigations)
   - [8.2 What's Not in This Post](#82-whats-not-in-this-post)

---

## 1. Attack Path Overview

```mermaid
flowchart LR
    subgraph RECON["① Reconnaissance"]
        direction TB
        A([nmap scan]) --> B["23/tcp telnet<br/>53/tcp domain<br/>80/tcp http"]
    end

    subgraph HW["② Teardown &amp; Firmware Extraction"]
        direction TB
        C["Physical teardown<br/>identify MX25L3206E flash"] --> D["Read via CH341A + flashrom<br/>→ Firmware.bin (4 MB)"]
        D --> E["Unpack with binwalk<br/>→ squashfs root filesystem"]
    end

    subgraph BD["③ The Backdoor"]
        direction TB
        F["cat /etc/passwd"] --> G["Active root hash, plus two<br/>generations of plaintext<br/>passwords left in comments"]
        G --> H["Cracked independently<br/>with hashcat (mode 500)<br/>→ WN523N2-B344"]
    end

    subgraph EX["④ Root Shell"]
        direction TB
        I(["telnet 192.168.11.1<br/>root / WN523N2-B344"]) --> J(["# root shell"])
    end

    RECON --> HW --> BD --> EX

    style A fill:#2d2d2d,color:#fff
    style J fill:#1a4a1a,color:#9fffb0
```

---

## 2. Reconnaissance

Before ripping the device apart, the first step was to see what the device exposed on the network.

Connecting to the device was as simple as turning it on and connecting to the WiFi access point it spawns in configuration mode (called `Repeater_E6493C`):

![List of nearby WiFi networks, with every network other than Repeater_E6493C blocked out](/assets/img/posts/wifi-range-extender/blog/wifi_scan.png)

After connecting to the access point's WiFi, it assigned the connecting host the following IP:

![NetworkManager connection details showing the assigned IP address, open security, and 2.4 GHz-only support](/assets/img/posts/wifi-range-extender/blog/wifi_settings.png)

With an IP assigned, we could now scan the device using nmap to determine which ports were listening on its network interface, using its default IP of `192.168.11.1`:

```bash
nmap 192.168.11.1
```

```
user@computer:~/workspace/wifi-range-extender$ nmap 192.168.11.1
Starting Nmap 7.80 ( https://nmap.org ) at 2026-07-12 22:30 AEST
Nmap scan report for zrlogin.cn (192.168.11.1)
Host is up (0.065s latency).
Not shown: 997 closed ports
PORT   STATE SERVICE
23/tcp open  telnet
53/tcp open  domain
80/tcp open  http

Nmap done: 1 IP address (1 host up) scanned in 1.88 seconds
```

![nmap scan of the device's default gateway address](/assets/img/posts/wifi-range-extender/reconnaissance/nmap_scan.png)

A couple of things stand out immediately: telnet is open by default, and the gateway address reverse-resolves to `zrlogin.cn` — what appears to be a hardcoded Chinese domain in the unit's local DNS response, and about the only hint I could find anywhere on or in this device as to who actually built it.

Port 80 serves the web admin UI.

![Web admin login page, still in Chinese despite the English language selector](/assets/img/posts/wifi-range-extender/reconnaissance/web_page.png)

With a baseline of what the device exposes, the next step was disassembling it.

Connecting telnet on port 23 resulted in a prompt for a username and password and the typical `admin`|`admin` combination and other common credential pairs did not work.

---

## 3. Device Teardown & Chip Identification

The following section outlines how the device can be torn down to its main PCB.

### 3.1 Physical Teardown

**Step 1.** Remove the single Phillips screw, hidden beneath one of the AC pins on the back of the unit, then pry the case open.

![Rear label and hidden screw location](/assets/img/posts/wifi-range-extender/teardown/001_teardown.jpg)

**Step 2.** Disconnect the two-pin connector feeding the AC-DC power supply daughterboard from the main board.

![Case opened, power supply daughterboard separated from the main board](/assets/img/posts/wifi-range-extender/teardown/002_remove_power_connector.jpg)

**Step 3.** Use pliers to pinch each of the six antenna clips and free them from the housing and then lift the main PCB clear.

![Main PCB partially removed, antennas still connected](/assets/img/posts/wifi-range-extender/teardown/003_disconnect_antennas.jpg)

**Step 4.** Fully remove the main board from the housing, exposing the two onboard 10/100 Ethernet ports and the SoC/flash/RAM footprint.

![Main board fully removed from housing](/assets/img/posts/wifi-range-extender/teardown/004_board_out.jpg)

### 3.2 PCB Overview

### 3.3 Front of Board

The four ICs of interest — SoC, DRAM, WiFi radio, and flash — are highlighted on the top of the board:

![Top of the main PCB with the four key ICs highlighted](/assets/img/posts/wifi-range-extender/teardown/005_top_board.jpg)

### 3.4 Rear of Board

The reverse side is largely bare — just RJ45 shielding, a thermal pad under the SoC, and a couple of LEDs:

![Bottom of the main PCB](/assets/img/posts/wifi-range-extender/teardown/006_bottom_board.jpg)

### 3.5 Chip Identification

The following table outlines each chip on the board and their function:

| Chip | Photo | Markings | Pinout | Description | Datasheet |
|------|-------|----------|--------|--------------|-----------|
| **RTL8196E**<br/>MIPS SoC<br/>Realtek · QFP | ![RTL8196E chip photo](/assets/img/posts/wifi-range-extender/chips/RTL8196E-G4112MG1_GG20.png){: style="border: 3px solid #ff9900; border-radius: 4px; width: 180px;"} | `RTL8196E`<br/>`G412MG1`<br/>`GG20 TAIWAN` | ![RTL8196E pinout diagram](/assets/img/posts/wifi-range-extender/pinouts/RTL8196E-pinout.png){: style="width: 180px;"} | Realtek RLX (MIPS) SoC with an integrated 10/100 switch. Runs RLX Linux 2.0, kernel 2.6.30.9 — the target chip for this post's firmware extraction and root shell. | *Not publicly available*<br/><span style="font-size: 0.85em; opacity: 0.7;">(Realtek, dev-partner NDA)</span> |
| **K4T1G164QG-BCE7**<br/>DDR SDRAM<br/>Samsung | ![Samsung K4T1G164QG chip photo](/assets/img/posts/wifi-range-extender/chips/SAMSUNG_K4T1G164QG-BCE7_EWDX02AAC.png){: style="border: 3px solid #ff0000; border-radius: 4px; width: 180px;"} | `SAMSUNG 416`<br/>`K4T1G164QG-BCE7`<br/>`EWDX02AAC` | ![K4T1G164QG pinout diagram](/assets/img/posts/wifi-range-extender/pinouts/K4T1G164QG-pinout.png){: style="width: 180px;"} | Samsung DDR SDRAM, the RTL8196E's working memory. Rated density comfortably covers the ~58 MB the running system reports as usable. | [K4T1G164QG (PDF)](/assets/docs/SAMSUNG_K4T1G164QG-datasheet.pdf) |
| **RTL8192ER**<br/>802.11n WiFi radio<br/>Realtek · QFN | ![RTL8192ER chip photo](/assets/img/posts/wifi-range-extender/chips/RTL8192ER_DCJ28H2_GE04.png){: style="border: 3px solid #0066ff; border-radius: 4px; width: 180px;"} | `RTL8192ER`<br/>`DCJ28H2`<br/>`GE04` | ![RTL8192ER pinout diagram](/assets/img/posts/wifi-range-extender/pinouts/RTL8192-pinout.png){: style="width: 180px;"} | Discrete Realtek 802.11n WiFi radio, companion to the RTL8196E — drives `wlan0` / `wlan0-vxd` (the WPS virtual AP). | *Not publicly available*<br/><span style="font-size: 0.85em; opacity: 0.7;">(Realtek, dev-partner NDA)</span> |
| **MX25L3206E**<br/>SPI NOR flash<br/>Macronix · SOIC-8 | ![MX25L3206E chip photo](/assets/img/posts/wifi-range-extender/chips/MXIC_MX_25L3206E_M2I-12G_3X022900_K164576.png){: style="border: 3px solid #ffff00; border-radius: 4px; width: 180px;"} | `MXIC MX`<br/>`25L3206E`<br/>`M2I-12G`<br/>`3X022900`<br/>`K164576` | ![MX25L3206E pinout diagram](/assets/img/posts/wifi-range-extender/pinouts/MX_25L3206E-pinout.png){: style="width: 180px;"} | Macronix 32 Mbit (4 MB) SPI NOR flash, confirmed by flashrom's chip detection. Holds `mtd0` (bootloader + config + kernel, 1.19 MB) and `mtd1` (squashfs root, 2.81 MB, read-only). | [MX25L3206E (PDF)](/assets/docs/MX_25L3206E-Datasheet.PDF) |

---

## 4. Firmware Extraction

### 4.1 Reading the Flash

With the `MX25L3206E` identified, it was removed from the range extender's PCB using a hot air gun:

![Hot air rework tool desoldering the SOIC-8 flash chip from the board](/assets/img/posts/wifi-range-extender/blog/desoldering_flash_memory.png)

The SPI flash chip was then placed in the caddy of a CH341A programmer (which has native SPI flash support) to pull a full dump of the chip:

![MX25L3206E flash chip seated in a SOIC-8 test clip on the CH341A programmer](/assets/img/posts/wifi-range-extender/blog/reading_the_flash.png)

With the flash memory seated in the programmer, the following command was run to extract its contents:

```bash
sudo flashrom --programmer ch341a_spi -c "MX25L3206E/MX25L3208E" -r Firmware.bin
```

![flashrom detecting and reading the MX25L3206E via CH341A](/assets/img/posts/wifi-range-extender/firmware-extraction/reading_flash.png)

### 4.2 Unpacking with Binwalk

With a raw copy of the range extender's flash memory, the next step was to unpack it with binwalk and extract all of the files of interest:

```bash
binwalk -e Firmware.bin
```

Binwalk picked apart the LZMA-compressed sections and successfully carved out a squashfs v4.0 root filesystem from the image:

![Binwalk output](/assets/img/posts/wifi-range-extender/firmware-extraction/firmware-unpacking-binwalk.png)

With the firmware image extracted, the partition layout was clear from the structure itself:

```
mtd0: boot loader + config + linux kernel   (1.19 MB)
mtd1: squashfs root filesystem              (2.81 MB, read-only)
```

![Extracted filesystem](/assets/img/posts/wifi-range-extender/firmware-extraction/file-system.png)

---

## 5. Finding the Backdoor — Root Password in `/etc/passwd`

With the root filesystem extracted, `/etc/passwd` was the first thing worth checking given the device had a telnet port open, and to my surprise, it appeared that each password hash was commented above each hash in plaintext:

```bash
cd _Firmware.bin.extracted/squashfs-root/etc
cat passwd
```

![ls of /etc followed by cat passwd, showing the active hash and two plaintext passwords left in comments](/assets/img/posts/wifi-range-extender/blog/finding_the_root_password.png)

```
#root:$1$m/MWG.e3$XoteFMUEo.0Bm5JF7Nd6T/:0:0:root:/:/bin/sh
#WN523N2-B344
root:$1$jIXk4Ylr$yNICbEAgdBBE3/9vYAZHj1:0:0:root:/:/bin/sh

#123456
#root:$1$$VoVf/KYFQeRzZMko7kHPX1:0:0:root:/:/bin/sh

nobody:x:0:0:nobody:/:/dev/null
```

Rather than speculating that these comments were in fact the plaintext passwords, hashcat was used to crack the password hashes with the discovered strings: 

```bash
echo '$1$jIXk4Ylr$yNICbEAgdBBE3/9vYAZHj1' > hash.txt
printf 'WN523N2-B344\n123456\n' > candidates.txt
hashcat -m 500 -a 0 hash.txt candidates.txt
```

The following output demonstrates that the comment above the first hash in /etc/passwd was, in fact, the correct plaintext password:

```
$1$jIXk4Ylr$yNICbEAgdBBE3/9vYAZHj1:WN523N2-B344

Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 500 (md5crypt, MD5 (Unix), Cisco-IOS $1$ (MD5))
Recovered........: 1/1 (100.00%) Digests
```

The above output independently confirms that comment in `/etc/passwd` is in fact the plaintext password for the device:

```
root / WN523N2-B344
```

---

## 6. Gaining Root Shell

With the root password for the device found, the next natural step was to test it against the device.

After resoldering the SPI flash memory and reconnecting to the device over WiFi, the following command was run to connect to its telnet port:

```bash
telnet 192.168.11.1
```

![Telnet session logging in as root and dropping to a shell](/assets/img/posts/wifi-range-extender/blog/logged_in_using_telnet.png)

```
Trying 192.168.11.1...
Connected to 192.168.11.1.
Escape character is '^]'.

rlx-linux login: root
Password:
RLX Linux version 2.0

For further information check:
http://processor.realtek.com/
#
```

Straight to a root shell — no exploit needed, just the password that was sitting in the file.

---

## 7. Summary

| Stage | Detail |
|-------|--------|
| Entry vector | Telnet, open by default, with a hardcoded root password |
| Recon | `nmap` — ports 23 (telnet), 53 (domain), 80 (http) |
| Flash extraction | CH341A + flashrom — `MX25L3206E`, 4 MB, read directly |
| Firmware unpacking | `binwalk` — squashfs root filesystem |
| The backdoor | `/etc/passwd` — active root hash, plus two generations of superseded plaintext passwords left in comments |
| Verification | Cracked independently with hashcat (mode 500) — matches the comment |
| Result | `telnet 192.168.11.1`, `root` / `WN523N2-B344` — instant root shell |

The device itself carries no branding anywhere — not on the case, not in the web UI, not in the firmware strings beyond a hardcoded Chinese domain in its DNS response. There's no vendor to name and, realistically, no one to report this to. The Realtek RTL819x platform underneath it shows up across a wide range of budget routers and range extenders, so a build process that leaves plaintext credentials sitting in a comment isn't necessarily unique to this one SKU.

That's the risk with hardware like this: it's not a zero-day, it's not clever — it's a manufacturing/dev artifact that should never have shipped, on a device cheap and anonymous enough that nobody is likely checking.

---

## 8. Appendix

### 8.1 Mitigations

| Finding | Fix |
|---------|-----|
| Root password hash + plaintext left in `/etc/passwd` | Never write plaintext credentials to disk — not in the same file, not commented out, not anywhere |
| Superseded credentials left in the file across builds | Strip old/commented entries from any file shipped in production firmware |
| Telnet enabled by default with a hardcoded root account | Disable telnet by default. |

### 8.2 What's Not in This Post

The web admin server on this device (port 80) turned up its own set of command-injection and default-credential findings, and the read-only filesystem raises some interesting persistence questions — neither is confirmed to the standard I'd want before publishing, so both are being left for a follow-up post once they've actually been tested against the live device rather than just reasoned about from the firmware.
