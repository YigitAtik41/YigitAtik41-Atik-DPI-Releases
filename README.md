# Atik DPIâ„¢ â€” YiÄŸit Atikâ„¢

**Atik DPI (`v2.9.10 LTS`)** by **YiÄŸit Atikâ„¢** is a lightweight, client-side local network optimization, encrypted DNS (DoH), and optional on-device ad, pop-up, and phishing/malware filtering utility for **Windows 10/11**, **Linux**, **macOS**, **Android (5â€“16)**, and **iOS**. Everything runs directly on your device without remote VPN servers or kernel drivers.

[English](#downloads) Â· [TÃ¼rkÃ§e](#tÃ¼rkÃ§e-aÃ§Ä±klama-ve-kurulum) Â· [Ğ ÑƒÑÑĞºĞ¸Ğ¹](#Ğ¾Ğ¿Ğ¸ÑĞ°Ğ½Ğ¸Ğµ-Ğ¸-ÑƒÑÑ‚Ğ°Ğ½Ğ¾Ğ²ĞºĞ°-Ğ½Ğ°-Ñ€ÑƒÑÑĞºĞ¾Ğ¼) Â· [FAQ](#frequently-asked-questions) Â· [License](LICENSE)

This repository publishes compiled releases and cryptographic SHA-256 verification digests only. Application source code is private.

## Downloads

| Platform | Package | Link |
| :--- | :--- | :--- |
| Windows (10 / 11 Â· x64 / x86) | `AtikDPI-Setup-v2.9.10.exe` (~707 KB) | [Direct Download](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.10.exe) Â· [Release](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Setup-v2.9.10.exe) |
| Linux (x64 â€” Arch, Ubuntu, Fedora) | `AtikDPI-Linux-x64-v2.9.10.tar.gz` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Linux-x64-v2.9.10.tar.gz) Â· [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| macOS (Apple Silicon) | `AtikDPI-macOS-v2.9.10.zip` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-macOS-v2.9.10.zip) Â· [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| Android (5.0 â€“ 16 / API 21â€“36) | `AtikDPI-Android-v2.9.10.apk` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Android-v2.9.10.apk) Â· [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |

## Installation

### Windows (10 / 11)
1. Download [`AtikDPI-Setup-v2.9.10.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.10.exe).
2. Run the installer (administrator privileges are not required; if Windows SmartScreen appears on an unsigned build, select **More info -> Run anyway**).
3. Future updates install in place from **Settings -> Check for updates** without resetting your configuration.

### Linux (x64)
Run the command below in a terminal to download and install `v2.9.10`:
```bash
curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Linux-x64-v2.9.10.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
```

### macOS (Apple Silicon)
1. Download [`AtikDPI-macOS-v2.9.10.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-macOS-v2.9.10.zip).
2. Extract the archive and move `Atik DPI.app` to your **Applications** folder.
3. On first launch, if macOS displays an unverified developer prompt, either right-click -> **Open** or run `xattr -cr "/Applications/Atik DPI.app"` in Terminal.

### Android (5.0 â€“ 16)
1. Download [`AtikDPI-Android-v2.9.10.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Android-v2.9.10.apk).
2. Open the APK file to install (allow installation from your browser or file manager if prompted).
3. Use **Settings -> Check for updates** inside the app to update in place while keeping your settings.

## Overview

- **Local Packet Handling:** Standards-compliant local connection optimization calibrated for web browsing, media, and community platforms.
- **Built-in Encrypted DNS (DoH):** Resolves DNS queries over HTTPS (Cloudflare Security, AdGuard, Mullvad, Quad9, Google) with automatic network profiling.
- **On-Device Ad, Pop-Up & Threat Filter:** Optional client-side filter for ad networks, trackers, intrusive pop-ups, phishing, cryptominers, and known malicious domains, plus custom allow/block lists and a Roblox prompt toggle.
- **Full-Device Mobile Safety:** On Android (5.0â€“16) and iOS, runs locally via the OS VPN interface while automatically excluding banking apps, e-Devlet, and core system portals.
- **Low Footprint:** Uses roughly 21 MB of memory with near-zero idle CPU usage.

## Checksum Verification (SHA-256)

Verify the Windows installer after downloading:

```powershell
Get-FileHash .\AtikDPI-Setup-v2.9.10.exe -Algorithm SHA256
```

Expected SHA-256 for `v2.9.10` (`AtikDPI-Setup-v2.9.10.exe`):

```text
dcc1c1a6161f30628623b6c5c5faabf50ab4f3f3c1358c00fb98dddd24c6ed2d
```

Checksums for all platforms are also recorded in [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Frequently Asked Questions

- **Does Atik DPI route my traffic through a remote VPN or change my IP address?**  
  No. All packet handling, encrypted DNS (DoH), and filtering run locally on your device (127.0.0.1 or an on-device OS tunnel). Your IP address does not change.
- **Does it collect browsing history or DNS queries?**  
  Never. Browsing history, visited URLs, DNS queries, and personal files are never collected or uploaded.
- **How do I update to a newer version?**  
  Open **Settings -> Check for updates** inside the app (Windows, Linux, macOS, and Android) to install updates in place while keeping your settings.

## Legal Notice, Privacy & Trademarks

- **Trademarks:** `Atik DPIâ„¢` and `YiÄŸit Atikâ„¢` are trademarks of YiÄŸit Atik (Â© 2026 YiÄŸit Atikâ„¢). Any third-party product or service names referenced for compatibility belong to their respective owners and imply no affiliation or endorsement.
- **General-Purpose Utility & Lawful Use:** Atik DPI is a general-purpose, client-side local network configuration and filtering utility. It does not circumvent authentication, paywalls, or authorized access controls, and does not access external services on the user's behalf.
- **Sole User Responsibility:** The user assumes sole and exclusive responsibility for ensuring that installation and use comply with applicable local laws, regulations, network policies, and third-party terms of service.
- **No Warranty & Limitation of Liability:** Provided strictly **"AS IS"** and **"AS AVAILABLE"** without warranty of any kind. To the maximum extent permitted by law, YiÄŸit Atikâ„¢ is not liable for any direct, indirect, incidental, consequential, or regulatory damages, service interruptions, or account actions arising from use or inability to use the software.
- **Privacy (KVKK / GDPR):** Minimal technical session and device-access status may be transmitted end-to-end encrypted using per-message `HKDF-SHA256` keys and `AES-256-GCM` over `TLS 1.2/1.3`.
- **Update & Binary Integrity:** Update checks read `update.json` over HTTPS and verify cryptographic `SHA-256` package digests before execution.
- **Anti-Tamper & License Restrictions:** Reverse engineering, decompilation, binary/memory patching, debugging, hooking, key extraction, or unauthorized redistribution of compiled binaries is prohibited.

See [`LICENSE`](LICENSE) for full binding terms.

---

## TÃ¼rkÃ§e AÃ§Ä±klama ve Kurulum

**Atik DPIâ„¢ (`v2.9.10 LTS`)** (**YiÄŸit Atikâ„¢**), Windows 10/11, Linux, macOS, Android (5â€“16) ve iOS iÃ§in yerel aÄŸ dÃ¼zenleme, yerleÅŸik ÅŸifreli DNS (DoH) ve isteÄŸe baÄŸlÄ± cihaz iÃ§i reklam, pop-up ve zararlÄ± alan adÄ± filtreleme sunan hafif bir yardÄ±mcÄ± yazÄ±lÄ±mdÄ±r. Uzak VPN sunucularÄ± veya Ã§ekirdek (kernel) sÃ¼rÃ¼cÃ¼sÃ¼ kullanmadan doÄŸrudan cihazÄ±nÄ±zda Ã§alÄ±ÅŸÄ±r.

Bu depoda yalnÄ±zca derlenmiÅŸ genel sÃ¼rÃ¼mler ve SHA-256 doÄŸrulama Ã¶zetleri paylaÅŸÄ±lÄ±r; uygulamanÄ±n kaynak kodu gizli tutulur.

### Ä°ndirme ve Kurulum

- **Windows (10 / 11 Â· x64 / x86):** [`AtikDPI-Setup-v2.9.10.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.10.exe) (~707 KB) dosyasÄ±nÄ± indirip Ã§alÄ±ÅŸtÄ±rÄ±n (yÃ¶netici izni gerekmez). Yeni sÃ¼rÃ¼mleri ayarlarÄ±nÄ±zÄ± kaybetmeden **Ayarlar -> GÃ¼ncellemeleri denetle** bÃ¶lÃ¼mÃ¼nden doÄŸrudan yÃ¼kleyebilirsiniz.
- **Linux (x64):**
  ```bash
  curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Linux-x64-v2.9.10.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
  ```
- **macOS (Apple Silicon):** [`AtikDPI-macOS-v2.9.10.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-macOS-v2.9.10.zip) arÅŸivini indirip `Atik DPI.app` dosyasÄ±nÄ± **Applications** klasÃ¶rÃ¼ne taÅŸÄ±yÄ±n (ilk aÃ§Ä±lÄ±ÅŸta uyarÄ± Ã§Ä±karsa saÄŸ tÄ±k -> **AÃ§** veya `xattr -cr "/Applications/Atik DPI.app"` komutunu kullanÄ±n).
- **Android (5.0 â€“ 16 / API 21â€“36):** [`AtikDPI-Android-v2.9.10.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Android-v2.9.10.apk) dosyasÄ±nÄ± indirip kurun (istenirse tarayÄ±cÄ±/dosya yÃ¶neticisi iÃ§in yÃ¼kleme izni verin). Uygulama iÃ§indeki **Ayarlar -> GÃ¼ncellemeleri denetle** dÃ¼ÄŸmesiyle ayarlarÄ±nÄ±zÄ± koruyarak yerinde gÃ¼ncelleyebilirsiniz.

### Genel Ã–zellikler

- **Yerel BaÄŸlantÄ± Ä°ÅŸleme:** Web gezintisi, medya ve topluluk platformlarÄ± iÃ§in standartlara uygun yerel baÄŸlantÄ± dÃ¼zenleme.
- **YerleÅŸik Åifreli DNS (DoH):** AÄŸ yapÄ±sÄ±na uygun ÅŸifreli DNS (Cloudflare Security, AdGuard, Mullvad, Quad9, Google) ile dÃ¼ÅŸÃ¼k gecikmeli Ã§Ã¶zÃ¼mleme.
- **Cihaz Ä°Ã§i Reklam, Pop-Up ve ZararlÄ± Filtresi:** Reklam aÄŸlarÄ±nÄ±, izleyicileri, pop-up yÃ¶nlendirmelerini, kimlik avÄ± (phishing), madenci ve zararlÄ± alan adlarÄ±nÄ± cihaz Ã¼zerinde durdurur; Ã¶zel beyaz/kara liste ve Roblox bildirim ayarÄ± sunar.
- **TÃ¼m Cihazlarda GÃ¼venli Koruma:** Android (5.0â€“16) ve iOS'ta yalnÄ±zca cihaz iÃ§i yerel VPN arabirimiyle Ã§alÄ±ÅŸÄ±r; bankacÄ±lÄ±k, e-Devlet ve temel sistem portallarÄ±nÄ± otomatik korur.
- **4 Dil & Hafif Ã‡alÄ±ÅŸma:** TÃ¼rkÃ§e, English, FranÃ§ais, Ğ ÑƒÑÑĞºĞ¸Ğ¹ arayÃ¼z; boÅŸta neredeyse sÄ±fÄ±r iÅŸlemci ve yaklaÅŸÄ±k 21 MB bellek tÃ¼ketimi.

### SÄ±kÃ§a Sorulan Sorular

- **Uzak VPN sunucusu var mÄ±, IP adresim deÄŸiÅŸir mi?** HayÄ±r. TÃ¼m iÅŸlemler yerel cihazÄ±nÄ±zda gerÃ§ekleÅŸir ve IP adresiniz deÄŸiÅŸmez.
- **Gezinti geÃ§miÅŸi veya DNS sorgularÄ± kaydediliyor mu?** Kesinlikle hayÄ±r.
- **Windows SmartScreen uyarÄ±sÄ± Ã§Ä±karsa ne yapmalÄ±yÄ±m?** AÃ§Ä±lan pencerede **Ek bilgi -> Yine de Ã§alÄ±ÅŸtÄ±r** seÃ§eneÄŸini kullanabilirsiniz.

### Dosya BÃ¼tÃ¼nlÃ¼ÄŸÃ¼ (SHA-256)

```powershell
Get-FileHash .\AtikDPI-Setup-v2.9.10.exe -Algorithm SHA256
```

`v2.9.10` (`AtikDPI-Setup-v2.9.10.exe`) beklenen Ã¶zeti:
`dcc1c1a6161f30628623b6c5c5faabf50ab4f3f3c1358c00fb98dddd24c6ed2d`

### Yasal Bilgilendirme, Gizlilik ve Marka

- **Marka HaklarÄ±:** `Atik DPIâ„¢` ve `YiÄŸit Atikâ„¢` ticari markalarÄ± YiÄŸit Atik'e aittir (Â© 2026 YiÄŸit Atikâ„¢). Uyumluluk amacÄ±yla anÄ±lan Ã¼Ã§Ã¼ncÃ¼ taraf isimleri kendi hak sahiplerine aittir; herhangi bir resmi baÄŸ veya onay ima etmez.
- **Genel AmaÃ§lÄ± KullanÄ±m ve KullanÄ±cÄ± SorumluluÄŸu:** Atik DPI; kullanÄ±cÄ±nÄ±n kendi cihazÄ±nda Ã§alÄ±ÅŸan genel amaÃ§lÄ± yerel aÄŸ yapÄ±landÄ±rma ve giden trafik filtreleme aracÄ±dÄ±r. YazÄ±lÄ±mÄ±n kurulumu ve kullanÄ±mÄ±nÄ±n yÃ¼rÃ¼rlÃ¼kteki yerel mevzuata, aÄŸ kurallarÄ±na ve Ã¼Ã§Ã¼ncÃ¼ taraf hizmet koÅŸullarÄ±na uygunluÄŸu tamamen kullanÄ±cÄ±nÄ±n sorumluluÄŸundadÄ±r.
- **Garanti Reddi ve Sorumluluk SÄ±nÄ±rÄ±:** YazÄ±lÄ±m yalnÄ±zca kiÅŸisel kullanÄ±m iÃ§in **"OLDUÄU GÄ°BÄ°"** sunulur; aÃ§Ä±k veya zÄ±mni hiÃ§bir garanti verilmez. YiÄŸit Atikâ„¢; yazÄ±lÄ±mÄ±n kullanÄ±mÄ±ndan doÄŸabilecek hiÃ§bir doÄŸrudan/dolaylÄ± zarardan, hizmet kesintisinden veya hesap yaptÄ±rÄ±mÄ±ndan sorumlu tutulamaz.
- **Gizlilik (KVKK / GDPR):** TarayÄ±cÄ± geÃ§miÅŸiniz, ziyaret ettiÄŸiniz adresler, DNS sorgularÄ±nÄ±z veya dosyalarÄ±nÄ±z asla toplanmaz. YalnÄ±zca temel teknik eriÅŸim ve oturum durumu mesaj baÅŸÄ±na `HKDF-SHA256` + `AES-256-GCM` ile ÅŸifrelenerek `TLS 1.2/1.3` Ã¼zerinden iletilebilir.
- **GÃ¼ncelleme ve Koruma:** GÃ¼ncellemeler HTTPS Ã¼zerinden `update.json` ve `SHA-256` Ã¶zetiyle doÄŸrulanÄ±r. Tersine mÃ¼hendislik, decompile, bellek mÃ¼dahalesi veya yetkisiz yeniden daÄŸÄ±tÄ±m yasaktÄ±r â€” baÄŸlayÄ±cÄ± koÅŸullar iÃ§in [`LICENSE`](LICENSE) dosyasÄ±na bakÄ±n.

---

## ĞĞ¿Ğ¸ÑĞ°Ğ½Ğ¸Ğµ Ğ¸ ÑƒÑÑ‚Ğ°Ğ½Ğ¾Ğ²ĞºĞ° Ğ½Ğ° Ñ€ÑƒÑÑĞºĞ¾Ğ¼

**Atik DPIâ„¢ (`v2.9.10 LTS`)** (**YiÄŸit Atikâ„¢**) â€” Ğ»Ñ‘Ğ³ĞºĞ°Ñ Ğ»Ğ¾ĞºĞ°Ğ»ÑŒĞ½Ğ°Ñ ÑƒÑ‚Ğ¸Ğ»Ğ¸Ñ‚Ğ° Ğ´Ğ»Ñ Ğ¾Ğ¿Ñ‚Ğ¸Ğ¼Ğ¸Ğ·Ğ°Ñ†Ğ¸Ğ¸ ÑĞµÑ‚ĞµĞ²Ñ‹Ñ… Ğ¿Ğ¾Ğ´ĞºĞ»ÑÑ‡ĞµĞ½Ğ¸Ğ¹, ÑˆĞ¸Ñ„Ñ€Ğ¾Ğ²Ğ°Ğ½Ğ½Ğ¾Ğ³Ğ¾ DNS (DoH) Ğ¸ Ğ»Ğ¾ĞºĞ°Ğ»ÑŒĞ½Ğ¾Ğ¹ Ğ±Ğ»Ğ¾ĞºĞ¸Ñ€Ğ¾Ğ²ĞºĞ¸ Ñ€ĞµĞºĞ»Ğ°Ğ¼Ñ‹, Ğ²ÑĞ¿Ğ»Ñ‹Ğ²Ğ°ÑÑ‰Ğ¸Ñ… Ğ¾ĞºĞ¾Ğ½, Ñ„Ğ¸ÑˆĞ¸Ğ½Ğ³Ğ° Ğ¸ Ğ²Ñ€ĞµĞ´Ğ¾Ğ½Ğ¾ÑĞ½Ñ‹Ñ… Ğ´Ğ¾Ğ¼ĞµĞ½Ğ¾Ğ² Ğ½Ğ° **Windows 10/11**, **Linux**, **macOS**, **Android (5â€“16)** Ğ¸ **iOS**. Ğ Ğ°Ğ±Ğ¾Ñ‚Ğ°ĞµÑ‚ Ğ¿Ğ¾Ğ»Ğ½Ğ¾ÑÑ‚ÑŒÑ Ğ½Ğ° Ğ²Ğ°ÑˆĞµĞ¼ ÑƒÑÑ‚Ñ€Ğ¾Ğ¹ÑÑ‚Ğ²Ğµ Ğ±ĞµĞ· ÑƒĞ´Ğ°Ğ»Ñ‘Ğ½Ğ½Ñ‹Ñ… VPN-ÑĞµÑ€Ğ²ĞµÑ€Ğ¾Ğ² Ğ¸ Ğ´Ñ€Ğ°Ğ¹Ğ²ĞµÑ€Ğ¾Ğ² ÑĞ´Ñ€Ğ°.

Ğ’ ÑÑ‚Ğ¾Ğ¼ Ñ€ĞµĞ¿Ğ¾Ğ·Ğ¸Ñ‚Ğ¾Ñ€Ğ¸Ğ¸ Ğ¿ÑƒĞ±Ğ»Ğ¸ĞºÑƒÑÑ‚ÑÑ Ñ‚Ğ¾Ğ»ÑŒĞºĞ¾ Ğ³Ğ¾Ñ‚Ğ¾Ğ²Ñ‹Ğµ ÑĞ±Ğ¾Ñ€ĞºĞ¸ Ğ¸ ĞºĞ¾Ğ½Ñ‚Ñ€Ğ¾Ğ»ÑŒĞ½Ñ‹Ğµ ÑÑƒĞ¼Ğ¼Ñ‹ SHA-256; Ğ¸ÑÑ…Ğ¾Ğ´Ğ½Ñ‹Ğ¹ ĞºĞ¾Ğ´ Ñ…Ñ€Ğ°Ğ½Ğ¸Ñ‚ÑÑ Ğ² Ğ¿Ñ€Ğ¸Ğ²Ğ°Ñ‚Ğ½Ğ¾Ğ¼ Ñ€ĞµĞ¿Ğ¾Ğ·Ğ¸Ñ‚Ğ¾Ñ€Ğ¸Ğ¸.

### Ğ¡ĞºĞ°Ñ‡Ğ¸Ğ²Ğ°Ğ½Ğ¸Ğµ Ğ¸ ÑƒÑÑ‚Ğ°Ğ½Ğ¾Ğ²ĞºĞ°

- **Windows (10 / 11 Â· x64 / x86):** Ğ¡ĞºĞ°Ñ‡Ğ°Ğ¹Ñ‚Ğµ Ğ¸ Ğ·Ğ°Ğ¿ÑƒÑÑ‚Ğ¸Ñ‚Ğµ [`AtikDPI-Setup-v2.9.10.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.10.exe) (~707 ĞšĞ‘), Ğ¿Ñ€Ğ°Ğ²Ğ° Ğ°Ğ´Ğ¼Ğ¸Ğ½Ğ¸ÑÑ‚Ñ€Ğ°Ñ‚Ğ¾Ñ€Ğ° Ğ½Ğµ Ñ‚Ñ€ĞµĞ±ÑƒÑÑ‚ÑÑ. ĞŸĞ¾ÑĞ»ĞµĞ´ÑƒÑÑ‰Ğ¸Ğµ Ğ¾Ğ±Ğ½Ğ¾Ğ²Ğ»ĞµĞ½Ğ¸Ñ ÑÑ‚Ğ°Ğ²ÑÑ‚ÑÑ Ğ¿Ñ€ÑĞ¼Ğ¾ Ğ¸Ğ· Ğ¿Ñ€Ğ¸Ğ»Ğ¾Ğ¶ĞµĞ½Ğ¸Ñ (**ĞĞ°ÑÑ‚Ñ€Ğ¾Ğ¹ĞºĞ¸ -> ĞŸÑ€Ğ¾Ğ²ĞµÑ€Ğ¸Ñ‚ÑŒ Ğ¾Ğ±Ğ½Ğ¾Ğ²Ğ»ĞµĞ½Ğ¸Ñ**).
- **Linux (x64):**
  ```bash
  curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Linux-x64-v2.9.10.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
  ```
- **macOS (Apple Silicon):** Ğ¡ĞºĞ°Ñ‡Ğ°Ğ¹Ñ‚Ğµ Ğ°Ñ€Ñ…Ğ¸Ğ² [`AtikDPI-macOS-v2.9.10.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-macOS-v2.9.10.zip) Ğ¸ Ğ¿ĞµÑ€ĞµĞ½ĞµÑĞ¸Ñ‚Ğµ `Atik DPI.app` Ğ² Ğ¿Ğ°Ğ¿ĞºÑƒ **ĞŸÑ€Ğ¾Ğ³Ñ€Ğ°Ğ¼Ğ¼Ñ‹ (Applications)** (Ğ¿Ñ€Ğ¸ Ğ¿ĞµÑ€Ğ²Ğ¾Ğ¼ Ğ·Ğ°Ğ¿ÑƒÑĞºĞµ Ğ²Ñ‹Ğ±ĞµÑ€Ğ¸Ñ‚Ğµ ĞŸĞšĞœ -> **ĞÑ‚ĞºÑ€Ñ‹Ñ‚ÑŒ** Ğ¸Ğ»Ğ¸ Ğ²Ñ‹Ğ¿Ğ¾Ğ»Ğ½Ğ¸Ñ‚Ğµ `xattr -cr "/Applications/Atik DPI.app"`).
- **Android (5.0 â€“ 16 / API 21â€“36):** Ğ¡ĞºĞ°Ñ‡Ğ°Ğ¹Ñ‚Ğµ Ğ¸ ÑƒÑÑ‚Ğ°Ğ½Ğ¾Ğ²Ğ¸Ñ‚Ğµ [`AtikDPI-Android-v2.9.10.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Android-v2.9.10.apk). ĞĞ±Ğ½Ğ¾Ğ²Ğ»ÑĞµÑ‚ÑÑ Ğ²Ğ½ÑƒÑ‚Ñ€Ğ¸ Ğ¿Ñ€Ğ¸Ğ»Ğ¾Ğ¶ĞµĞ½Ğ¸Ñ Ñ‡ĞµÑ€ĞµĞ· **ĞĞ°ÑÑ‚Ñ€Ğ¾Ğ¹ĞºĞ¸ -> ĞŸÑ€Ğ¾Ğ²ĞµÑ€Ğ¸Ñ‚ÑŒ Ğ¾Ğ±Ğ½Ğ¾Ğ²Ğ»ĞµĞ½Ğ¸Ñ** Ñ ÑĞ¾Ñ…Ñ€Ğ°Ğ½ĞµĞ½Ğ¸ĞµĞ¼ Ğ²ÑĞµÑ… Ğ½Ğ°ÑÑ‚Ñ€Ğ¾ĞµĞº.

### ĞÑĞ½Ğ¾Ğ²Ğ½Ñ‹Ğµ Ğ²Ğ¾Ğ·Ğ¼Ğ¾Ğ¶Ğ½Ğ¾ÑÑ‚Ğ¸

- **Ğ›Ğ¾ĞºĞ°Ğ»ÑŒĞ½Ğ°Ñ Ğ¾Ğ±Ñ€Ğ°Ğ±Ğ¾Ñ‚ĞºĞ° Ğ¿Ğ°ĞºĞµÑ‚Ğ¾Ğ²:** ĞĞ°ÑÑ‚Ñ€Ğ¾Ğ¹ĞºĞ° ÑĞµÑ‚ĞµĞ²Ñ‹Ñ… ÑĞ¾ĞµĞ´Ğ¸Ğ½ĞµĞ½Ğ¸Ğ¹ Ğ² ÑĞ¾Ğ¾Ñ‚Ğ²ĞµÑ‚ÑÑ‚Ğ²Ğ¸Ğ¸ ÑĞ¾ ÑÑ‚Ğ°Ğ½Ğ´Ğ°Ñ€Ñ‚Ğ°Ğ¼Ğ¸ Ğ´Ğ»Ñ Ğ±Ñ€Ğ°ÑƒĞ·ĞµÑ€Ğ¾Ğ², Ğ¼ĞµĞ´Ğ¸Ğ° Ğ¸ Ğ¾Ğ±Ñ‰ĞµĞ½Ğ¸Ñ Ğ±ĞµĞ· Ğ»Ğ¸ÑˆĞ½ĞµĞ³Ğ¾ Ğ¿Ğ¸Ğ½Ğ³Ğ°.
- **Ğ’ÑÑ‚Ñ€Ğ¾ĞµĞ½Ğ½Ñ‹Ğ¹ ÑˆĞ¸Ñ„Ñ€Ğ¾Ğ²Ğ°Ğ½Ğ½Ñ‹Ğ¹ DNS (DoH):** ĞŸÑ€Ğ¾Ñ„Ğ¸Ğ»Ğ¸ Ğ´Ğ»Ñ Ğ¿Ñ€Ğ¾Ğ²Ğ°Ğ¹Ğ´ĞµÑ€Ğ¾Ğ² (Ğ²ĞºĞ»ÑÑ‡Ğ°Ñ Ğ Ğ¾ÑÑĞ¸Ñ, Ğ¡ĞĞ“ Ğ¸ Ğ¢ÑƒÑ€Ñ†Ğ¸Ñ) Ğ¸ Ğ¿Ğ¾Ğ´Ğ´ĞµÑ€Ğ¶ĞºĞ° Cloudflare Security, AdGuard, Mullvad, Quad9, Google.
- **Ğ›Ğ¾ĞºĞ°Ğ»ÑŒĞ½Ñ‹Ğ¹ AdBlock Ğ¸ Ğ·Ğ°Ñ‰Ğ¸Ñ‚Ğ° Ğ¾Ñ‚ ÑƒĞ³Ñ€Ğ¾Ğ·:** Ğ‘Ğ»Ğ¾ĞºĞ¸Ñ€Ğ¾Ğ²ĞºĞ° Ñ€ĞµĞºĞ»Ğ°Ğ¼Ñ‹, Ñ‚Ñ€ĞµĞºĞµÑ€Ğ¾Ğ², pop-up Ñ€ĞµĞ´Ğ¸Ñ€ĞµĞºÑ‚Ğ¾Ğ², Ñ„Ğ¸ÑˆĞ¸Ğ½Ğ³Ğ°, ĞºÑ€Ğ¸Ğ¿Ñ‚Ğ¾Ğ¼Ğ°Ğ¹Ğ½ĞµÑ€Ğ¾Ğ² Ğ¸ Ğ²Ñ€ĞµĞ´Ğ¾Ğ½Ğ¾ÑĞ½Ñ‹Ñ… ÑĞ°Ğ¹Ñ‚Ğ¾Ğ² Ğ½Ğ° ÑƒÑÑ‚Ñ€Ğ¾Ğ¹ÑÑ‚Ğ²Ğµ; Ğ±ĞµĞ»Ñ‹Ğ¹ Ğ¸ Ñ‡Ñ‘Ñ€Ğ½Ñ‹Ğ¹ ÑĞ¿Ğ¸ÑĞºĞ¸, Ğ° Ñ‚Ğ°ĞºĞ¶Ğµ Ğ½Ğ°ÑÑ‚Ñ€Ğ¾Ğ¹ĞºĞ° Ğ¾ĞºĞ¾Ğ½ Roblox.
- **Ğ‘ĞµĞ·Ğ¾Ğ¿Ğ°ÑĞ½Ğ¾ÑÑ‚ÑŒ Ğ½Ğ° ÑĞ¼Ğ°Ñ€Ñ‚Ñ„Ğ¾Ğ½Ğ°Ñ…:** ĞĞ° Android (5â€“16) Ğ¸ iOS Ñ€Ğ°Ğ±Ğ¾Ñ‚Ğ°ĞµÑ‚ Ñ‡ĞµÑ€ĞµĞ· Ğ»Ğ¾ĞºĞ°Ğ»ÑŒĞ½Ñ‹Ğ¹ Ğ¸Ğ½Ñ‚ĞµÑ€Ñ„ĞµĞ¹Ñ VPN ÑƒÑÑ‚Ñ€Ğ¾Ğ¹ÑÑ‚Ğ²Ğ°, Ğ½Ğµ Ğ¼ĞµĞ½ÑÑ IP Ğ¸ Ğ¸ÑĞºĞ»ÑÑ‡Ğ°Ñ Ğ±Ğ°Ğ½ĞºĞ¾Ğ²ÑĞºĞ¸Ğµ Ğ¿Ñ€Ğ¸Ğ»Ğ¾Ğ¶ĞµĞ½Ğ¸Ñ Ğ¸ Ğ³Ğ¾ÑÑĞµÑ€Ğ²Ğ¸ÑÑ‹.
- **4 ÑĞ·Ñ‹ĞºĞ° Ğ¸ Ğ¼Ğ°Ğ»Ñ‹Ğ¹ Ğ²ĞµÑ:** Ğ ÑƒÑÑĞºĞ¸Ğ¹, TÃ¼rkÃ§e, English, FranÃ§ais; Ğ¾ĞºĞ¾Ğ»Ğ¾ 21 ĞœĞ‘ Ğ¿Ğ°Ğ¼ÑÑ‚Ğ¸ Ğ¸ Ğ¿Ğ¾Ñ‡Ñ‚Ğ¸ Ğ½ÑƒĞ»ĞµĞ²Ğ°Ñ Ğ½Ğ°Ğ³Ñ€ÑƒĞ·ĞºĞ° Ğ² Ğ¿Ñ€Ğ¾ÑÑ‚Ğ¾Ğµ.

### Ğ§Ğ°ÑÑ‚Ñ‹Ğµ Ğ²Ğ¾Ğ¿Ñ€Ğ¾ÑÑ‹

- **ĞœĞµĞ½ÑĞµÑ‚ÑÑ Ğ»Ğ¸ Ğ¼Ğ¾Ğ¹ IP-Ğ°Ğ´Ñ€ĞµÑ Ğ¸ ĞµÑÑ‚ÑŒ Ğ»Ğ¸ ÑƒĞ´Ğ°Ğ»Ñ‘Ğ½Ğ½Ñ‹Ğ¹ VPN?** ĞĞµÑ‚. Ğ’ÑÑ Ğ¾Ğ±Ñ€Ğ°Ğ±Ğ¾Ñ‚ĞºĞ° Ğ¿Ñ€Ğ¾Ğ¸ÑÑ…Ğ¾Ğ´Ğ¸Ñ‚ Ğ»Ğ¾ĞºĞ°Ğ»ÑŒĞ½Ğ¾ Ğ½Ğ° ÑƒÑÑ‚Ñ€Ğ¾Ğ¹ÑÑ‚Ğ²Ğµ, IP-Ğ°Ğ´Ñ€ĞµÑ Ğ¾ÑÑ‚Ğ°Ñ‘Ñ‚ÑÑ Ğ¿Ñ€ĞµĞ¶Ğ½Ğ¸Ğ¼.
- **Ğ¡Ğ¾Ğ±Ğ¸Ñ€Ğ°ĞµÑ‚ÑÑ Ğ»Ğ¸ Ğ¸ÑÑ‚Ğ¾Ñ€Ğ¸Ñ ÑĞ°Ğ¹Ñ‚Ğ¾Ğ² Ğ¸Ğ»Ğ¸ DNS-Ğ·Ğ°Ğ¿Ñ€Ğ¾ÑÑ‹?** ĞĞ¸ĞºĞ¾Ğ³Ğ´Ğ°. Ğ˜ÑÑ‚Ğ¾Ñ€Ğ¸Ñ Ğ±Ñ€Ğ°ÑƒĞ·ĞµÑ€Ğ°, URL Ğ¸ Ñ„Ğ°Ğ¹Ğ»Ñ‹ Ğ½Ğµ ÑĞ¾Ğ±Ğ¸Ñ€Ğ°ÑÑ‚ÑÑ Ğ¸ Ğ½Ğµ Ğ¾Ñ‚Ğ¿Ñ€Ğ°Ğ²Ğ»ÑÑÑ‚ÑÑ.

### ĞŸÑ€Ğ°Ğ²Ğ¾Ğ²Ğ°Ñ Ğ¸Ğ½Ñ„Ğ¾Ñ€Ğ¼Ğ°Ñ†Ğ¸Ñ, ĞºĞ¾Ğ½Ñ„Ğ¸Ğ´ĞµĞ½Ñ†Ğ¸Ğ°Ğ»ÑŒĞ½Ğ¾ÑÑ‚ÑŒ Ğ¸ Ñ‚Ğ¾Ğ²Ğ°Ñ€Ğ½Ñ‹Ğµ Ğ·Ğ½Ğ°ĞºĞ¸

- **Ğ¢Ğ¾Ğ²Ğ°Ñ€Ğ½Ñ‹Ğµ Ğ·Ğ½Ğ°ĞºĞ¸:** `Atik DPIâ„¢` Ğ¸ `YiÄŸit Atikâ„¢` ÑĞ²Ğ»ÑÑÑ‚ÑÑ Ñ‚Ğ¾Ğ²Ğ°Ñ€Ğ½Ñ‹Ğ¼Ğ¸ Ğ·Ğ½Ğ°ĞºĞ°Ğ¼Ğ¸ YiÄŸit Atik (Â© 2026 YiÄŸit Atikâ„¢). Ğ¡Ñ‚Ğ¾Ñ€Ğ¾Ğ½Ğ½Ğ¸Ğµ Ğ½Ğ°Ğ·Ğ²Ğ°Ğ½Ğ¸Ñ ÑƒĞºĞ°Ğ·Ğ°Ğ½Ñ‹ Ğ¸ÑĞºĞ»ÑÑ‡Ğ¸Ñ‚ĞµĞ»ÑŒĞ½Ğ¾ Ğ´Ğ»Ñ ÑĞ¾Ğ²Ğ¼ĞµÑÑ‚Ğ¸Ğ¼Ğ¾ÑÑ‚Ğ¸ Ğ¸ Ğ½Ğµ Ğ¿Ğ¾Ğ´Ñ€Ğ°Ğ·ÑƒĞ¼ĞµĞ²Ğ°ÑÑ‚ Ğ°Ñ„Ñ„Ğ¸Ğ»Ğ¸Ñ€Ğ¾Ğ²Ğ°Ğ½Ğ½Ğ¾ÑÑ‚Ğ¸.
- **Ğ—Ğ°ĞºĞ¾Ğ½Ğ½Ğ¾Ğµ Ğ»Ğ¸Ñ‡Ğ½Ğ¾Ğµ Ğ¸ÑĞ¿Ğ¾Ğ»ÑŒĞ·Ğ¾Ğ²Ğ°Ğ½Ğ¸Ğµ Ğ¸ Ğ¾Ñ‚ĞºĞ°Ğ· Ğ¾Ñ‚ Ğ³Ğ°Ñ€Ğ°Ğ½Ñ‚Ğ¸Ğ¹:** ĞŸÑ€Ğ¾Ğ³Ñ€Ğ°Ğ¼Ğ¼Ğ° Ğ¿Ñ€ĞµĞ´Ğ½Ğ°Ğ·Ğ½Ğ°Ñ‡ĞµĞ½Ğ° Ñ‚Ğ¾Ğ»ÑŒĞºĞ¾ Ğ´Ğ»Ñ Ğ»Ğ¸Ñ‡Ğ½Ğ¾Ğ³Ğ¾ Ğ·Ğ°ĞºĞ¾Ğ½Ğ½Ğ¾Ğ³Ğ¾ Ğ¸ÑĞ¿Ğ¾Ğ»ÑŒĞ·Ğ¾Ğ²Ğ°Ğ½Ğ¸Ñ Ğ² ĞºĞ°Ñ‡ĞµÑÑ‚Ğ²Ğµ ÑƒĞ½Ğ¸Ğ²ĞµÑ€ÑĞ°Ğ»ÑŒĞ½Ğ¾Ğ³Ğ¾ ÑĞµÑ‚ĞµĞ²Ğ¾Ğ³Ğ¾ Ğ¸Ğ½ÑÑ‚Ñ€ÑƒĞ¼ĞµĞ½Ñ‚Ğ° Ğ¸ Ğ»Ğ¾ĞºĞ°Ğ»ÑŒĞ½Ğ¾Ğ³Ğ¾ Ñ„Ğ¸Ğ»ÑŒÑ‚Ñ€Ğ°. ĞŸÑ€ĞµĞ´Ğ¾ÑÑ‚Ğ°Ğ²Ğ»ÑĞµÑ‚ÑÑ **Â«ĞšĞĞš Ğ•Ğ¡Ğ¢Ğ¬Â» (AS IS)** Ğ±ĞµĞ· Ğ³Ğ°Ñ€Ğ°Ğ½Ñ‚Ğ¸Ğ¹; Ğ¿Ğ¾Ğ»ÑŒĞ·Ğ¾Ğ²Ğ°Ñ‚ĞµĞ»ÑŒ Ğ½ĞµÑÑ‘Ñ‚ Ğ¿Ğ¾Ğ»Ğ½ÑƒÑ Ğ¾Ñ‚Ğ²ĞµÑ‚ÑÑ‚Ğ²ĞµĞ½Ğ½Ğ¾ÑÑ‚ÑŒ Ğ·Ğ° ÑĞ¾Ğ±Ğ»ÑĞ´ĞµĞ½Ğ¸Ğµ Ğ·Ğ°ĞºĞ¾Ğ½Ğ¾Ğ´Ğ°Ñ‚ĞµĞ»ÑŒÑÑ‚Ğ²Ğ° ÑĞ²Ğ¾ĞµĞ¹ ÑÑ‚Ñ€Ğ°Ğ½Ñ‹ Ğ¸ ÑƒÑĞ»Ğ¾Ğ²Ğ¸Ğ¹ Ğ¿Ñ€Ğ¾Ğ²Ğ°Ğ¹Ğ´ĞµÑ€Ğ°.
- **ĞšĞ¾Ğ½Ñ„Ğ¸Ğ´ĞµĞ½Ñ†Ğ¸Ğ°Ğ»ÑŒĞ½Ğ¾ÑÑ‚ÑŒ Ğ¸ Ğ·Ğ°Ñ‰Ğ¸Ñ‚Ğ°:** ĞœĞ¸Ğ½Ğ¸Ğ¼Ğ°Ğ»ÑŒĞ½Ñ‹Ğ¹ Ñ‚ĞµÑ…Ğ½Ğ¸Ñ‡ĞµÑĞºĞ¸Ğ¹ ÑÑ‚Ğ°Ñ‚ÑƒÑ ÑĞµÑÑĞ¸Ğ¸ ÑˆĞ¸Ñ„Ñ€ÑƒĞµÑ‚ÑÑ Ğ¿Ğ¾ ÑÑ…ĞµĞ¼Ğµ `HKDF-SHA256` + `AES-256-GCM` Ğ¿Ğ¾Ğ²ĞµÑ€Ñ… `TLS 1.2/1.3`; Ğ¿Ğ°ĞºĞµÑ‚Ñ‹ Ğ¾Ğ±Ğ½Ğ¾Ğ²Ğ»ĞµĞ½Ğ¸Ğ¹ Ğ¿Ñ€Ğ¾Ğ²ĞµÑ€ÑÑÑ‚ÑÑ Ğ¿Ğ¾ `SHA-256`. ĞĞ±Ñ€Ğ°Ñ‚Ğ½Ğ°Ñ Ñ€Ğ°Ğ·Ñ€Ğ°Ğ±Ğ¾Ñ‚ĞºĞ°, Ğ´ĞµĞºĞ¾Ğ¼Ğ¿Ğ¸Ğ»ÑÑ†Ğ¸Ñ Ğ¸ Ğ½ĞµÑĞ°Ğ½ĞºÑ†Ğ¸Ğ¾Ğ½Ğ¸Ñ€Ğ¾Ğ²Ğ°Ğ½Ğ½Ğ¾Ğµ Ñ€Ğ°ÑĞ¿Ñ€Ğ¾ÑÑ‚Ñ€Ğ°Ğ½ĞµĞ½Ğ¸Ğµ Ğ·Ğ°Ğ¿Ñ€ĞµÑ‰ĞµĞ½Ñ‹. ĞŸĞ¾Ğ»Ğ½Ñ‹Ğµ ÑƒÑĞ»Ğ¾Ğ²Ğ¸Ñ: [`LICENSE`](LICENSE).