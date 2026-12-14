# Atik DPI

Atik DPI (`v2.9.0 LTS`) is a lightweight local network optimization, encrypted DNS (DoH), and optional on-device ad and pop-up filtering utility. It runs directly on your device without remote proxy servers or kernel drivers.

This repository hosts compiled public releases and verification checksums only. Application source code is kept private.

## Downloads

| Platform | Package | Link |
| :--- | :--- | :--- |
| Windows (x64 / x86) | `AtikDPI-Setup-v2.9.0.exe` (~676 KB) | [Direct Download](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.0.exe) · [Release](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-Setup-v2.9.0.exe) |
| Linux (x64) | `AtikDPI-Linux-x64-v2.9.0.tar.gz` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-Linux-x64-v2.9.0.tar.gz) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| macOS (Universal) | `AtikDPI-macOS-v2.9.0.zip` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-macOS-v2.9.0.zip) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| Android (5.0 – 16 / API 21–36) | `AtikDPI-Android-v2.9.0.apk` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-Android-v2.9.0.apk) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |

## Installation

### Windows
1. Download [`AtikDPI-Setup-v2.9.0.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.0.exe).
2. Run the installer (administrator privileges are not required).
3. Future updates can be installed in place from **Settings -> Check for updates** without resetting your configuration.

### Linux (x64)
Run the command below in a terminal to download and install `v2.9.0`:
```bash
curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-Linux-x64-v2.9.0.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
```

### macOS
1. Download [`AtikDPI-macOS-v2.9.0.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-macOS-v2.9.0.zip).
2. Extract the archive and move `Atik DPI.app` to your **Applications** folder.

### Android
1. Download [`AtikDPI-Android-v2.9.0.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-Android-v2.9.0.apk).
2. Open the APK file to install (allow installation from your browser or file manager if prompted).
3. Use **Settings -> Check for updates** inside the app to update in place while keeping your settings.

## Overview

- **Local Packet Handling:** Standards-compliant local connection splitting calibrated for web browsing, media, and community platforms.
- **Built-in Encrypted DNS (DoH):** Resolves DNS queries over HTTPS with automatic network profiling.
- **On-Device Content & Ad Filter:** Optional client-side filter for ad networks, trackers, and intrusive pop-ups while preserving normal site functionality and essential portals.
- **Low Footprint:** Uses roughly 21 MB of memory with near-zero idle CPU usage.

## Checksum Verification (SHA-256)

Verify the Windows installer after downloading:

```powershell
Get-FileHash .\AtikDPI-Setup-v2.9.0.exe -Algorithm SHA256
```

Expected SHA-256 for `v2.9.0` (`AtikDPI-Setup-v2.9.0.exe`):

```text
b680de37a805d8c2abb48e9d2a25d43fa0d049bc9e44ce6ebb85185a684ce900
```

Checksums for all platforms are also recorded in [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Legal Notice, Privacy & License

- **General Terms & Responsibility:** Atik DPI is provided strictly **"AS IS"**, without warranty of any kind, solely for personal, lawful, non-commercial use on the user's own device. The user assumes full responsibility for complying with applicable local laws, regulations, and third-party terms of service.
- **Privacy:** Atik DPI never collects, logs, or uploads browsing history, visited URLs, DNS queries, or personal files. Minimal technical status and access-control telemetry may be exchanged end-to-end encrypted (`AES-256-GCM` over `TLS 1.2/1.3`).
- **Update Integrity:** Update checks verify `update.json` over HTTPS and validate the package `SHA-256` digest before applying any update.
- **Protection & Restrictions:** Reverse engineering, decompilation, binary patching, or unauthorized redistribution of compiled binaries is prohibited.

Copyright © 2026 Yiğit Atik™. See [`LICENSE`](LICENSE) for full terms.

---

## Türkçe Açıklama ve Kurulum

Atik DPI (`v2.9.0 LTS`), yerel ağ düzenleme, yerleşik şifreli DNS (DoH) ve isteğe bağlı cihaz içi reklam/pop-up filtreleme sunan hafif bir yardımcı yazılımdır. Uzak sunucular veya çekirdek (kernel) sürücüsü kullanmadan doğrudan cihazınızda çalışır.

Bu depoda yalnızca derlenmiş genel sürümler ve SHA-256 doğrulama özetleri paylaşılır; uygulamanın kaynak kodu gizli tutulur.

### İndirme ve Kurulum

- **Windows (x64 / x86):** [`AtikDPI-Setup-v2.9.0.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.0.exe) (~676 KB) dosyasını indirip çalıştırın (yönetici izni gerekmez). Yeni sürümleri ayarlarınızı kaybetmeden uygulama içindeki **Ayarlar -> Güncellemeleri denetle** bölümünden doğrudan yükleyebilirsiniz.
- **Linux (x64):**
  ```bash
  curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-Linux-x64-v2.9.0.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
  ```
- **macOS:** [`AtikDPI-macOS-v2.9.0.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-macOS-v2.9.0.zip) arşivini indirip `Atik DPI.app` dosyasını **Applications** klasörüne taşıyın.
- **Android (5.0 – 16 / API 21–36):** [`AtikDPI-Android-v2.9.0.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.0/AtikDPI-Android-v2.9.0.apk) dosyasını indirip kurun (istenirse tarayıcı/dosya yöneticisi için yükleme izni verin). Uygulama içindeki **Ayarlar -> Güncellemeleri denetle** düğmesiyle ayarlarınızı koruyarak yerinde güncelleyebilirsiniz.

### Genel Özellikler

- **Yerel Bağlantı İşleme:** Web gezintisi, medya ve topluluk platformları için standartlara uygun yerel bağlantı düzenleme.
- **Yerleşik Şifreli DNS (DoH):** Ağ yapısına uygun şifreli DNS çözümlemesi ile düşük gecikme.
- **Cihaz İçi Reklam ve Pop-Up Filtresi:** İzleyicileri ve istenmeyen açılır pencereleri cihaz üzerinde engeller; temel hizmetler ve portallar kesintisiz çalışır.
- **Hafif Çalışma:** Boşta neredeyse sıfır işlemci ve yaklaşık 21 MB bellek tüketir.

### Dosya Bütünlüğü (SHA-256)

İndirdiğiniz Windows kurulum dosyasını doğrulamak için PowerShell üzerinde şu komutu çalıştırabilirsiniz:

```powershell
Get-FileHash .\AtikDPI-Setup-v2.9.0.exe -Algorithm SHA256
```

`v2.9.0` (`AtikDPI-Setup-v2.9.0.exe`) beklenen özeti:
`b680de37a805d8c2abb48e9d2a25d43fa0d049bc9e44ce6ebb85185a684ce900`

### Yasal Bilgilendirme, Gizlilik ve Lisans

- **Kullanım Koşulları ve Sorumluluk:** Atik DPI, yalnızca kişisel ve yasalara uygun kullanım amacıyla **"OLDUĞU GİBİ"** (herhangi bir garanti verilmeksizin) sunulur. Yazılımın yürürlükteki yerel mevzuata ve üçüncü taraf hizmet koşullarına uygun kullanımından doğan tüm sorumluluk kullanıcıya aittir.
- **Gizlilik:** Atik DPI tarayıcı geçmişinizi, ziyaret ettiğiniz adresleri, DNS sorgularınızı veya kişisel dosyalarınızı asla toplamaz ve paylaşmaz. Yalnızca temel teknik durum ve erişim kontrol bilgileri cihaz üzerinde `AES-256-GCM` ile şifrelenip `TLS 1.2/1.3` üzerinden iletilebilir.
- **Güncelleme Güvenliği:** Güncelleme denetimleri yalnızca bu depodaki `update.json` dosyasını okur ve kurulum dosyasının `SHA-256` özetini doğrulamadan çalıştırmaz.
- **Koruma ve Kısıtlamalar:** Yayınlanan ikili dosyalar üzerinde tersine mühendislik, kod çözümleme (decompilation), yama veya izinsiz yeniden dağıtım yasaktır. Telif Hakkı © 2026 Yiğit Atik™ — ayrıntılı koşullar için [`LICENSE`](LICENSE) dosyasına bakın.