# Atik DPI

Atik DPI (`v2.8.0`) is a lightweight, local DPI bypass tool with built-in DNS-over-HTTPS (DoH) and on-device ad and pop-up filtering. It runs directly on your device without third-party VPN servers or kernel drivers.

This repository hosts compiled public releases and verification checksums only. Application source code is kept private.

## Downloads

| Platform | Package | Link |
| :--- | :--- | :--- |
| Windows (x64 / x86) | `AtikDPI-Setup.exe` (~657 KB) | [Direct Download](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup.exe) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| Linux (x64) | `AtikDPI-Linux-x64.tar.gz` | [GitHub Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| macOS (Universal) | `AtikDPI-macOS.zip` | [GitHub Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| Android (5.0 – 15 / API 21–35) | `AtikDPI-Android.apk` | [GitHub Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |

## Installation

### Windows
1. Download [`AtikDPI-Setup.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup.exe).
2. Run the installer (administrator privileges are not required).
3. Future updates can be installed in place from **Settings -> Check for updates** without resetting your configuration.

### Linux (x64)
Run the command below in a terminal to download and install the latest build:
```bash
curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest/download/AtikDPI-Linux-x64.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
```

### macOS
1. Download `AtikDPI-macOS.zip` from [GitHub Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest).
2. Extract the archive and move `Atik DPI.app` to your **Applications** folder.

### Android
1. Download `AtikDPI-Android.apk` from [GitHub Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest).
2. Open the APK file to install (allow installation from your browser or file manager if prompted).
3. Use **Settings -> Check for updates** inside the app to update in place while keeping your settings.

## Features

- **SNI TLS Fragmentation:** Multi-record TLS splitting calibrated for Discord, Roblox, YouTube, and general web browsing.
- **Built-in Encrypted DNS (DoH):** Resolves DNS queries over HTTPS with automatic ISP and region profiling.
- **On-Device Ad & Pop-Up Filter:** Blocks trackers, redirect chains, and intrusive pop-ups (including anime, manga, streaming, and adult sites) while keeping Discord, Roblox gameplay, banking portals, e-Devlet, and core CDNs uninterrupted.
- **Roblox Prompt Toggle:** Optional setting to hide in-page Robux purchase prompts in the browser.
- **Low Footprint:** Uses roughly 21 MB of memory with near-zero idle CPU usage.

## Checksum Verification (SHA-256)

Verify the Windows installer after downloading:

```powershell
Get-FileHash .\AtikDPI-Setup.exe -Algorithm SHA256
```

Expected SHA-256 for `v2.8.0` (`AtikDPI-Setup.exe`):

```text
cb81760a262f08129a33787c86cf5aec46207f3d79da596549a05e629a2bce2d
```

Reference checksums are also recorded in [`SHA256SUMS.txt`](SHA256SUMS.txt).

## Privacy, Security & License

- **Privacy:** Atik DPI never collects, logs, or uploads browsing history, visited URLs, DNS queries, or personal files. Minimal application status and session telemetry are encrypted on-device using `AES-256-GCM` and sent exclusively over `TLS 1.2/1.3`.
- **Update Integrity:** Update checks read `update.json` from this repository over HTTPS and verify the installer `SHA-256` digest before applying any update.
- **Protection & Terms:** Reverse engineering, decompilation, binary patching, or automated tampering against published binaries is prohibited.

Copyright © 2026 Yiğit Atik™. See [`LICENSE`](LICENSE) for terms.

---

## Türkçe Açıklama ve Kurulum

Atik DPI (`v2.8.0`), yerleşik şifreli DNS (DoH) ve cihaz içi reklam/pop-up filtreleme özelliklerine sahip yerel bir DPI aşma aracıdır. Herhangi bir harici VPN sunucusu veya çekirdek (kernel) sürücüsü kullanmadan doğrudan cihazınızda çalışır.

Bu depoda yalnızca derlenmiş genel sürümler ve SHA-256 doğrulama özetleri paylaşılır; uygulamanın kaynak kodu gizli tutulur.

### İndirme ve Kurulum

- **Windows (x64 / x86):** [AtikDPI-Setup.exe](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup.exe) (~657 KB) dosyasını indirip çalıştırın (yönetici izni gerekmez). Yeni sürümleri ayarlarınızı kaybetmeden uygulama içindeki **Ayarlar -> Güncellemeleri denetle** bölümünden doğrudan yükleyebilirsiniz.
- **Linux (x64):**
  ```bash
  curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest/download/AtikDPI-Linux-x64.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
  ```
- **macOS:** [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) sayfasından `AtikDPI-macOS.zip` arşivini indirip `Atik DPI.app` dosyasını **Applications** klasörüne taşıyın.
- **Android (5.0 – 15 / API 21–35):** [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) sayfasından `AtikDPI-Android.apk` dosyasını indirip kurun (istenirse tarayıcı/dosya yöneticisi için yükleme izni verin). Uygulama içindeki **Ayarlar -> Güncellemeleri denetle** düğmesiyle ayarlarınızı koruyarak yerinde güncelleyebilirsiniz.

### Özellikler

- **Çoklu SNI TLS Parçalama:** Discord, Roblox, YouTube ve tarayıcı trafiği için optimize edilmiş yerel DPI aşma motoru.
- **Yerleşik Şifreli DNS (DoH):** İnternet sağlayıcısı ve bölge profilini otomatik tarayarak gecikmeyi düşük tutar.
- **Cihaz İçi Reklam ve Pop-Up Engelleyici:** İzleyicileri, yönlendirme zincirlerini ve anime/manga, video ve yetişkin içerik sitelerindeki pop-up pencerelerini engeller; Discord, Roblox oyun trafiği, bankacılık siteleri ve e-Devlet bağlantılarını bozmaz.
- **Roblox Satın Alma Uyarı Ayarı:** Tarayıcı içi Robux kullanım bildirimlerini gizleme seçeneği sunar.
- **Hafif Çalışma:** Boşta neredeyse sıfır işlemci ve yaklaşık 21 MB bellek tüketir.

### Dosya Bütünlüğü (SHA-256)

İndirdiğiniz Windows kurulum dosyasını doğrulamak için PowerShell üzerinde şu komutu çalıştırabilirsiniz:

```powershell
Get-FileHash .\AtikDPI-Setup.exe -Algorithm SHA256
```

`v2.8.0` (`AtikDPI-Setup.exe`) beklenen özeti:
`cb81760a262f08129a33787c86cf5aec46207f3d79da596549a05e629a2bce2d`

### Gizlilik, Güvenlik ve Lisans

- **Gizlilik:** Atik DPI tarayıcı geçmişinizi, ziyaret ettiğiniz adresleri, DNS sorgularınızı veya kişisel dosyalarınızı asla toplamaz ve paylaşmaz. Yalnızca temel oturum ve sürüm durumu cihaz üzerinde `AES-256-GCM` ile şifrelenip `TLS 1.2/1.3` üzerinden iletilir.
- **Güncelleme Güvenliği:** Güncelleme denetimleri yalnızca bu depodaki `update.json` dosyasını okur ve kurulum dosyasının `SHA-256` özetini doğrulamadan çalıştırmaz.
- **Koruma ve Koşullar:** Yayınlanan ikili dosyalar üzerinde tersine mühendislik, kod çözümleme (decompilation) veya yama/müdahale girişimleri yasaktır. Telif Hakkı © 2026 Yiğit Atik™ — koşullar için [`LICENSE`](LICENSE) dosyasına bakın.
