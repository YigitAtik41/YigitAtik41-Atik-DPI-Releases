# Atik DPI

Atik DPI (`v2.9.7 LTS`) is a lightweight local network optimization, encrypted DNS (DoH), and optional on-device ad and pop-up filtering utility. It runs directly on your device without remote proxy servers or kernel drivers.

This repository hosts compiled public releases and verification checksums only. Application source code is kept private.

## Downloads

| Platform | Package | Link |
| :--- | :--- | :--- |
| Windows (x64 / x86) | `AtikDPI-Setup-v2.9.7.exe` (~696 KB) | [Direct Download](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.7.exe) · [Release](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-Setup-v2.9.7.exe) |
| Linux (x64) | `AtikDPI-Linux-x64-v2.9.7.tar.gz` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-Linux-x64-v2.9.7.tar.gz) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| macOS (Apple Silicon) | `AtikDPI-macOS-v2.9.7.zip` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-macOS-v2.9.7.zip) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| Android (5.0 – 16 / API 21–36) | `AtikDPI-Android-v2.9.7.apk` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-Android-v2.9.7.apk) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |

## Installation

### Windows
1. Download [`AtikDPI-Setup-v2.9.7.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.7.exe).
2. Run the installer (administrator privileges are not required).
3. Future updates can be installed in place from **Settings -> Check for updates** without resetting your configuration.

### Linux (x64)
Run the command below in a terminal to download and install `v2.9.7`:
```bash
curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-Linux-x64-v2.9.7.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
```

### macOS
1. Download [`AtikDPI-macOS-v2.9.7.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-macOS-v2.9.7.zip).
2. Extract the archive and move `Atik DPI.app` to your **Applications** folder.
3. On first launch, if macOS displays an unverified developer prompt, either right-click -> **Open** or run `xattr -cr "/Applications/Atik DPI.app"` in Terminal.

### Android
1. Download [`AtikDPI-Android-v2.9.7.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-Android-v2.9.7.apk).
2. Open the APK file to install (allow installation from your browser or file manager if prompted).
3. Use **Settings -> Check for updates** inside the app to update in place while keeping your settings.

## Overview

- **Local Packet Handling:** Standards-compliant local connection optimization calibrated for web browsing, media, and community platforms.
- **Built-in Encrypted DNS (DoH):** Resolves DNS queries over HTTPS (Cloudflare Security, AdGuard, Mullvad, Quad9, Google) with automatic network profiling.
- **On-Device Ad, Pop-Up & Threat Filter:** Optional client-side filter for ad networks, trackers, intrusive pop-ups, phishing, cryptominers, and known malicious domains, plus custom allow/block lists and a Roblox prompt toggle.
- **Full-Device Mobile Safety:** On Android (5.0–16) and iOS, runs locally via the OS VPN interface while automatically excluding banking apps, e-Devlet, and core system portals.
- **Low Footprint:** Uses roughly 21 MB of memory with near-zero idle CPU usage.

## Checksum Verification (SHA-256)

Verify the Windows installer after downloading:

```powershell
Get-FileHash .\AtikDPI-Setup-v2.9.7.exe -Algorithm SHA256
```

Expected SHA-256 for `v2.9.7` (`AtikDPI-Setup-v2.9.7.exe`):

```text
f555c8ae49caa141d4bc88695a9cc3931cfadfc18d195c38f930a7b6759ade84
```

Checksums for all platforms are also recorded in [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Legal Notice, Privacy & License

- **General-Purpose Utility & Lawful Use:** Atik DPI is a general-purpose, client-side local network configuration and filtering utility. It does not circumvent authentication, paywalls, or authorized access controls, and does not access external services on the user's behalf.
- **Sole User Responsibility:** The user assumes sole and exclusive responsibility for ensuring that installation and use comply with applicable local laws, regulations, network policies, and third-party terms of service.
- **No Warranty & Limitation of Liability:** Provided strictly **"AS IS"** and **"AS AVAILABLE"** without warranty of any kind. To the maximum extent permitted by law, the author is not liable for any direct, indirect, incidental, consequential, or regulatory damages, service interruptions, or account actions arising from use or inability to use the software.
- **No Affiliation / Trademarks:** `Atik DPI` and `Yiğit Atik™` are trademarks of Yiğit Atik. Any third-party service names mentioned for compatibility belong to their respective owners and imply no affiliation or endorsement.
- **Privacy (KVKK / GDPR):** Atik DPI never collects, inspects, stores, or uploads browsing history, visited URLs, DNS queries, packet payloads, or personal files. Minimal technical session and device-access status may be transmitted end-to-end encrypted using per-message `HKDF-SHA256` keys and `AES-256-GCM` over `TLS 1.2/1.3`.
- **Update & Binary Integrity:** Update checks read `update.json` over HTTPS and verify cryptographic `SHA-256` package digests before execution.
- **Anti-Tamper & License Restrictions:** Reverse engineering, decompilation, binary/memory patching, debugging, hooking, key extraction, or unauthorized redistribution of compiled binaries is prohibited.

Copyright © 2026 Yiğit Atik™. See [`LICENSE`](LICENSE) for full binding terms.

---

## Türkçe Açıklama ve Kurulum

Atik DPI (`v2.9.7 LTS`), yerel ağ düzenleme, yerleşik şifreli DNS (DoH) ve isteğe bağlı cihaz içi reklam/pop-up filtreleme sunan hafif bir yardımcı yazılımdır. Uzak sunucular veya çekirdek (kernel) sürücüsü kullanmadan doğrudan cihazınızda çalışır.

Bu depoda yalnızca derlenmiş genel sürümler ve SHA-256 doğrulama özetleri paylaşılır; uygulamanın kaynak kodu gizli tutulur.

### İndirme ve Kurulum

- **Windows (x64 / x86):** [`AtikDPI-Setup-v2.9.7.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.7.exe) (~696 KB) dosyasını indirip çalıştırın (yönetici izni gerekmez). Yeni sürümleri ayarlarınızı kaybetmeden uygulama içindeki **Ayarlar -> Güncellemeleri denetle** bölümünden doğrudan yükleyebilirsiniz.
- **Linux (x64):**
  ```bash
  curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-Linux-x64-v2.9.7.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
  ```
- **macOS (Apple Silicon):** [`AtikDPI-macOS-v2.9.7.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-macOS-v2.9.7.zip) arşivini indirip `Atik DPI.app` dosyasını **Applications** klasörüne taşıyın (ilk açılışta uyarı çıkarsa sağ tık -> **Aç** veya `xattr -cr "/Applications/Atik DPI.app"` komutunu kullanın).
- **Android (5.0 – 16 / API 21–36):** [`AtikDPI-Android-v2.9.7.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.7/AtikDPI-Android-v2.9.7.apk) dosyasını indirip kurun (istenirse tarayıcı/dosya yöneticisi için yükleme izni verin). Uygulama içindeki **Ayarlar -> Güncellemeleri denetle** düğmesiyle ayarlarınızı koruyarak yerinde güncelleyebilirsiniz.

### Genel Özellikler

- **Yerel Bağlantı İşleme:** Web gezintisi, medya ve topluluk platformları için standartlara uygun yerel bağlantı düzenleme.
- **Yerleşik Şifreli DNS (DoH):** Ağ yapısına uygun şifreli DNS (Cloudflare Security, AdGuard, Mullvad, Quad9, Google) ile düşük gecikmeli çözümleme.
- **Cihaz İçi Reklam, Pop-Up ve Zararlı Filtresi:** Reklam ağlarını, izleyicileri, pop-up yönlendirmelerini, kimlik avı (phishing), madenci ve zararlı alan adlarını cihaz üzerinde durdurur; özel beyaz/kara liste ve Roblox bildirim ayarı sunar.
- **Tüm Cihazlarda Güvenli Koruma:** Android (5.0–16) ve iOS'ta yalnızca cihaz içi yerel VPN arabirimiyle çalışır; bankacılık, e-Devlet ve temel sistem portallarını otomatik korur.
- **Hafif Çalışma:** Boşta neredeyse sıfır işlemci ve yaklaşık 21 MB bellek tüketir.

### Dosya Bütünlüğü (SHA-256)

İndirdiğiniz Windows kurulum dosyasını doğrulamak için PowerShell üzerinde şu komutu çalıştırabilirsiniz:

```powershell
Get-FileHash .\AtikDPI-Setup-v2.9.7.exe -Algorithm SHA256
```

`v2.9.7` (`AtikDPI-Setup-v2.9.7.exe`) beklenen özeti:
`f555c8ae49caa141d4bc88695a9cc3931cfadfc18d195c38f930a7b6759ade84`

### Yasal Bilgilendirme, Gizlilik ve Lisans

- **Genel Amaçlı Kullanım:** Atik DPI; kullanıcının kendi cihazında çalışan genel amaçlı bir yerel ağ yapılandırma ve giden trafik filtreleme aracıdır. Kimlik doğrulama, ödeme duvarı veya yetkili erişim kontrollerini aşmaya yönelik değildir.
- **Tek ve Münhasır Kullanıcı Sorumluluğu:** Yazılımın kurulumu ve kullanımının yürürlükteki yerel mevzuata, ağ kurallarına ve üçüncü taraf hizmet koşullarına uygun olduğundan emin olmak tamamen kullanıcının sorumluluğundadır.
- **Garanti Reddi ve Sorumluluk Sınırı:** Yazılım yalnızca kişisel kullanım için **"OLDUĞU GİBİ"** sunulur; açık veya zımni hiçbir garanti verilmez. Yazar; yazılımın kullanımından doğabilecek hiçbir doğrudan/dolaylı zarardan, hizmet kesintisinden veya hesap yaptırımından sorumlu tutulamaz.
- **Marka ve Tarafsızlık:** `Atik DPI` ve `Yiğit Atik™` ticari markaları Yiğit Atik'e aittir. Uyumluluk amacıyla anılan üçüncü taraf isimleri kendi hak sahiplerine aittir; herhangi bir resmi bağ veya onay ima etmez.
- **Gizlilik (KVKK / GDPR):** Tarayıcı geçmişiniz, ziyaret ettiğiniz adresler, DNS sorgularınız, paket içerikleriniz veya kişisel dosyalarınız asla toplanmaz ve saklanmaz. Yalnızca temel teknik erişim ve oturum durumu bilgileri mesaj başına `HKDF-SHA256` + `AES-256-GCM` ile şifrelenerek `TLS 1.2/1.3` üzerinden iletilebilir.
- **Güncelleme ve Bütünlük:** Güncelleme denetimleri HTTPS üzerinden `update.json` dosyasını doğrular ve paketin `SHA-256` özetini kontrol etmeden çalıştırmaz.
- **Koruma ve Kısıtlamalar:** Derlenmiş ikili dosyalar üzerinde tersine mühendislik, kod çözümleme (decompilation), bellek/ikili yama, izinsiz analiz veya yeniden dağıtım yasaktır. Telif Hakkı © 2026 Yiğit Atik™ — bağlayıcı koşullar için [`LICENSE`](LICENSE) dosyasına bakın.