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
  alt: "AliExpress listing photo advertising this range extender as WiFi 6, dual-band, 1200M"
---

AliExpress had this "1200M WiFi 6" range extender going for $2 delivered, as part of some clearance promotion — six gain antennas, "2.4G 5G Dual-Band," all the buzzwords a 2026 buyer wants to see. No branding anywhere on the box or the unit itself, just a sticker on the back defaulting to `192.168.11.1`.

What was actually running inside told a different story. The WiFi radio is a single 2.4GHz 802.11n chip — there's no 5GHz hardware in here at all, let alone WiFi 6 — sitting on top of a Linux kernel from 2009. And the root password isn't even hashed-and-hidden the way it's supposed to be: it's sitting in a comment, in plaintext, in `/etc/passwd`, right next to the hash it belongs to.

This post is a short one: cheap, no-name IoT hardware like this often ships with manufacturing and dev leftovers still baked in, and this device is as clean an example of that as I've come across. Here's how it was found.

## Table of Contents

1. [Attack Path Overview](#1-attack-path-overview)
2. [Reconnaissance](#2-reconnaissance)
3. [Device Teardown & Chip Identification](#3-device-teardown--chip-identification)
   - [3.1 Physical Teardown](#31-physical-teardown)
   - [3.2 Chip Identification](#32-chip-identification)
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

Before touching a screwdriver, the first step was to see what the device exposed on the network:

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

A couple of things stand out immediately: telnet is open by default, and the gateway address reverse-resolves to `zrlogin.cn` — a hardcoded Chinese domain baked into the unit's local DNS response, and about the only hint anywhere on or in this device as to who actually built it.

Port 80 serves the web admin UI. Even with the language dropdown set to English, the page itself never actually translates:

![Web admin login page, still in Chinese despite the English language selector](/assets/img/posts/wifi-range-extender/reconnaissance/web_page.png)

With a baseline of what the device exposes, the next step was disassembling it.

---

## 3. Device Teardown & Chip Identification

### 3.1 Physical Teardown

**Step 1.** Remove the single Phillips screw, hidden beneath one of the AC pins on the back of the unit, then pry the case open.

![Rear label and hidden screw location](/assets/img/posts/wifi-range-extender/teardown/001_teardown.jpg)

**Step 2.** Disconnect the two-pin connector feeding the AC-DC power supply daughterboard from the main board.

![Case opened, power supply daughterboard separated from the main board](/assets/img/posts/wifi-range-extender/teardown/002_remove_power_connector.jpg)

**Step 3.** Lift the main PCB clear, then use pliers to pinch each of the six antenna clips and free them from the housing.

![Main PCB partially removed, antennas still connected](/assets/img/posts/wifi-range-extender/teardown/003_disconnect_antennas.jpg)

**Step 4.** Fully remove the main board from the housing, exposing the two onboard 10/100 Ethernet ports and the SoC/flash/RAM footprint.

![Main board fully removed from housing](/assets/img/posts/wifi-range-extender/teardown/004_board_out.jpg)

The four ICs of interest — SoC, DRAM, WiFi radio, and flash — are highlighted on the top of the board:

![Top of the main PCB with the four key ICs highlighted](/assets/img/posts/wifi-range-extender/teardown/005_top_board.jpg)

The reverse side is largely bare, just RJ45 shielding and a thermal pad under the SoC:

![Bottom of the main PCB](/assets/img/posts/wifi-range-extender/teardown/006_bottom_board.jpg)

### 3.2 Chip Identification

<table>
<thead>
<tr>
<th>Chip</th>
<th>Photo</th>
<th>Markings</th>
<th>Pinout</th>
<th>Description</th>
<th>Datasheet</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>RTL8196E</strong><br/>MIPS SoC<br/>Realtek · QFP</td>
<td><img src="/assets/img/posts/wifi-range-extender/chips/RTL8196E-G4112MG1_GG20.png" style="border: 3px solid #ff9800; border-radius: 4px; width: 180px;"/></td>
<td><code>RTL8196E</code><br/><code>G412MG1</code><br/><code>GG20 TAIWAN</code></td>
<td><img src="/assets/img/posts/wifi-range-extender/pinouts/RTL8196E-pinout.png" style="width: 180px;"/></td>
<td>Realtek RLX (MIPS) SoC with an integrated 10/100 switch. Runs RLX Linux 2.0, kernel 2.6.30.9 — the target chip for this post's firmware extraction and root shell.</td>
<td><a href="/assets/docs/RTL8196E-datasheet.PDF">RTL8196E (PDF)</a></td>
</tr>
<tr>
<td><strong>K4T1G164QG-BCE7</strong><br/>DDR SDRAM<br/>Samsung</td>
<td><img src="/assets/img/posts/wifi-range-extender/chips/SAMSUNG_K4T1G164QG-BCE7_EWDX02AAC.png" style="border: 3px solid #f44336; border-radius: 4px; width: 180px;"/></td>
<td><code>SAMSUNG 416</code><br/><code>K4T1G164QG-BCE7</code><br/><code>EWDX02AAC</code></td>
<td><img src="/assets/img/posts/wifi-range-extender/pinouts/K4T1G164QG-pinout.png" style="width: 180px;"/></td>
<td>Samsung DDR SDRAM, the RTL8196E's working memory. Rated density comfortably covers the ~58 MB the running system reports as usable.</td>
<td><a href="/assets/docs/SAMSUNG_K4T1G164QG-datasheet.pdf">K4T1G164QG (PDF)</a></td>
</tr>
<tr>
<td><strong>RTL8192ER</strong><br/>802.11n WiFi radio<br/>Realtek · QFN</td>
<td><img src="/assets/img/posts/wifi-range-extender/chips/RTL8192ER_DCJ28H2_GE04.png" style="border: 3px solid #2196f3; border-radius: 4px; width: 180px;"/></td>
<td><code>RTL8192ER</code><br/><code>DCJ28H2</code><br/><code>GE04</code></td>
<td><img src="/assets/img/posts/wifi-range-extender/pinouts/RTL8192-pinout.png" style="width: 180px;"/></td>
<td>Discrete Realtek 802.11n WiFi radio, companion to the RTL8196E — drives `wlan0` / `wlan0-vxd` (the WPS virtual AP).</td>
<td><a href="/assets/docs/RTL8192ER-Datasheet.PDF">RTL8192ER (PDF)</a></td>
</tr>
<tr>
<td><strong>MX25L3206E</strong><br/>SPI NOR flash<br/>Macronix · SOIC-8</td>
<td><img src="/assets/img/posts/wifi-range-extender/chips/MXIC_MX_25L3206E_M2I-12G_3X022900_K164576.png" style="border: 3px solid #fdd835; border-radius: 4px; width: 180px;"/></td>
<td><code>MXIC MX</code><br/><code>25L3206E</code><br/><code>M2I-12G</code><br/><code>3X022900</code><br/><code>K164576</code></td>
<td><img src="/assets/img/posts/wifi-range-extender/pinouts/MX_25L3206E-pinout.png" style="width: 180px;"/></td>
<td>Macronix 32 Mbit (4 MB) SPI NOR flash, confirmed by flashrom's chip detection. Holds `mtd0` (bootloader + config + kernel, 1.19 MB) and `mtd1` (squashfs root, 2.81 MB, read-only).</td>
<td><a href="/assets/docs/MX_25L3206E-Datasheet.PDF">MX25L3206E (PDF)</a></td>
</tr>
</tbody>
</table>

---

## 4. Firmware Extraction

### 4.1 Reading the Flash

With the `MX25L3206E` identified, a CH341A — a low-cost USB programmer with native SPI support — was used to pull a full dump of the chip:

```bash
sudo flashrom --programmer ch341a_spi -c "MX25L3206E/MX25L3208E" -r Firmware.bin
```

![flashrom detecting and reading the MX25L3206E via CH341A](/assets/img/posts/wifi-range-extender/firmware-extraction/reading_flash.png)

Flashrom's JEDEC ID match is ambiguous across several same-ID Macronix parts (`MX25L3205(A)`, `MX25L3205D/MX25L3208D`, `MX25L3206E/MX25L3208E`, `MX25L3273F`, `MX25L3233F/MX25L3273E`) — the marking read directly off the package (`MXIC MX 25L3206E`) is what confirms this is the right one. The resulting `Firmware.bin` is 4,194,304 bytes (4 MB), matching the chip's rated 32 Mbit capacity exactly.

### 4.2 Unpacking with Binwalk

```bash
binwalk -e Firmware.bin
```

<details markdown="1">
<summary>binwalk output</summary>

```bash
user@computer:~/workspace/wifi-range-extender$ binwalk -e Firmware.bin 

DECIMAL       HEXADECIMAL     DESCRIPTION
--------------------------------------------------------------------------------
4800          0x12C0          LZMA compressed data, properties: 0x5D, dictionary size: 8388608 bytes, uncompressed size: 60736 bytes
75800         0x12818         LZMA compressed data, properties: 0x5D, dictionary size: 8388608 bytes, uncompressed size: 3013896 bytes
206872        0x32818         LZMA compressed data, properties: 0x5D, dictionary size: 8388608 bytes, uncompressed size: 3150932 bytes
1147408       0x118210        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 131072 bytes
1183726       0x120FEE        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 131072 bytes
1216939       0x1291AB        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 51058 bytes
1245184       0x130000        Squashfs filesystem, little endian, version 4.0, compression:lzma, size: 937770 bytes, 562 inodes, blocksize: 131072 bytes, created: 2038-03-18 13:58:24
2227283       0x21FC53        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 95888 bytes
2253386       0x22624A        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 126612 bytes
2302428       0x2321DC        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 129642 bytes
2318917       0x236245        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 96192 bytes
2347629       0x23D26D        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 119076 bytes
2369187       0x2426A3        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 128426 bytes
2391407       0x247D6F        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 22492 bytes
2395924       0x248F14        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 130782 bytes
2415824       0x24DCD0        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 122637 bytes
2433754       0x2522DA        LZMA compressed data, properties: 0x5D, dictionary size: 131072 bytes, uncompressed size: 125789 bytes
```

</details>

![Binwalk output](/assets/img/posts/wifi-range-extender/firmware-extraction/firmware-unpacking-binwalk.png)

Partition layout confirmed on-device via `mount`:

```
mtd0: boot loader + config + linux kernel   (1.19 MB)
mtd1: squashfs root filesystem              (2.81 MB, read-only)
```

![Extracted filesystem](/assets/img/posts/wifi-range-extender/firmware-extraction/file-system.png)

---

## 5. Finding the Backdoor — Root Password in `/etc/passwd`

With the root filesystem extracted, `/etc/passwd` was the first thing worth checking — and it didn't disappoint:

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

> This file is basically a changelog of every root password this device has ever shipped with. The active line is the uncommented one in the middle — but two older, superseded root entries are still sitting there, commented out, each with its plaintext password left directly above it: `WN523N2-B344` (current) and `123456` (an older build). Whatever tool generates this file writes the plaintext next to the hash every time the password changes, and never cleans up the old lines. `cat /etc/passwd` is the entire attack.
{: .prompt-danger }

The plaintext for the active line was already sitting right there, but it's worth cracking it independently rather than trusting a comment blindly. The hash is `$1$` (md5crypt):

```bash
echo '$1$jIXk4Ylr$yNICbEAgdBBE3/9vYAZHj1' > hash.txt
printf 'WN523N2-B344\n123456\n' > candidates.txt
hashcat -m 500 -a 0 hash.txt candidates.txt
```

```
$1$jIXk4Ylr$yNICbEAgdBBE3/9vYAZHj1:WN523N2-B344

Session..........: hashcat
Status...........: Cracked
Hash.Mode........: 500 (md5crypt, MD5 (Unix), Cisco-IOS $1$ (MD5))
Recovered........: 1/1 (100.00%) Digests
```

Confirmed independently of the comment:

```
root / WN523N2-B344
```

---

## 6. Gaining Root Shell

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
| Root password hash + plaintext left in `/etc/passwd` | Never write plaintext credentials to disk once hashed — not in the same file, not commented out, not anywhere |
| Superseded credentials left in the file across builds | Strip old/commented entries from any file shipped in production firmware |
| Telnet enabled by default with a hardcoded root account | Disable telnet by default, or require a physical reset-button press to enable it |

### 8.2 What's Not in This Post

The web admin server on this device (port 80) turned up its own set of command-injection and default-credential findings, and the read-only filesystem raises some interesting persistence questions — neither is confirmed to the standard I'd want before publishing, so both are being left for a follow-up post once they've actually been tested against the live device rather than just reasoned about from the firmware.
