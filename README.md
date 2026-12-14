# Atik DPI™ — Yiğit Atik™

**Atik DPI (`v2.9.10 LTS`)** by **Yiğit Atik™** is a lightweight, client-side local network optimization, encrypted DNS (DoH), and optional on-device ad, pop-up, and phishing/malware filtering utility for **Windows 10/11**, **Linux**, **macOS**, **Android (5–16)**, and **iOS**. Everything runs directly on your device without remote VPN servers or kernel drivers.

[English](#downloads) · [Türkçe](#türkçe-açıklama-ve-kurulum) · [Русский](#описание-и-установка-на-русском) · [FAQ](#frequently-asked-questions) · [License](LICENSE)

This repository publishes compiled releases and cryptographic SHA-256 verification digests only. Application source code is private.

## Downloads

| Platform | Package | Link |
| :--- | :--- | :--- |
| Windows (10 / 11 · x64 / x86) | `AtikDPI-Setup-v2.9.10.exe` (~707 KB) | [Direct Download](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.10.exe) · [Release](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Setup-v2.9.10.exe) |
| Linux (x64 — Arch, Ubuntu, Fedora) | `AtikDPI-Linux-x64-v2.9.10.tar.gz` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Linux-x64-v2.9.10.tar.gz) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| macOS (Apple Silicon) | `AtikDPI-macOS-v2.9.10.zip` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-macOS-v2.9.10.zip) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |
| Android (5.0 – 16 / API 21–36) | `AtikDPI-Android-v2.9.10.apk` | [Download](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Android-v2.9.10.apk) · [Releases](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/latest) |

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

### Android (5.0 – 16)
1. Download [`AtikDPI-Android-v2.9.10.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Android-v2.9.10.apk).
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

- **Trademarks:** `Atik DPI™` and `Yiğit Atik™` are trademarks of Yiğit Atik (© 2026 Yiğit Atik™). Any third-party product or service names referenced for compatibility belong to their respective owners and imply no affiliation or endorsement.
- **General-Purpose Utility & Lawful Use:** Atik DPI is a general-purpose, client-side local network configuration and filtering utility. It does not circumvent authentication, paywalls, or authorized access controls, and does not access external services on the user's behalf.
- **Sole User Responsibility:** The user assumes sole and exclusive responsibility for ensuring that installation and use comply with applicable local laws, regulations, network policies, and third-party terms of service.
- **No Warranty & Limitation of Liability:** Provided strictly **"AS IS"** and **"AS AVAILABLE"** without warranty of any kind. To the maximum extent permitted by law, Yiğit Atik™ is not liable for any direct, indirect, incidental, consequential, or regulatory damages, service interruptions, or account actions arising from use or inability to use the software.
- **Privacy (KVKK / GDPR):** Minimal technical session and device-access status may be transmitted end-to-end encrypted using per-message `HKDF-SHA256` keys and `AES-256-GCM` over `TLS 1.2/1.3`.
- **Update & Binary Integrity:** Update checks read `update.json` over HTTPS and verify cryptographic `SHA-256` package digests before execution.
- **Anti-Tamper & License Restrictions:** Reverse engineering, decompilation, binary/memory patching, debugging, hooking, key extraction, or unauthorized redistribution of compiled binaries is prohibited.

See [`LICENSE`](LICENSE) for full binding terms.

---

## Türkçe Açıklama ve Kurulum

**Atik DPI™ (`v2.9.10 LTS`)** (**Yiğit Atik™**), Windows 10/11, Linux, macOS, Android (5–16) ve iOS için yerel ağ düzenleme, yerleşik şifreli DNS (DoH) ve isteğe bağlı cihaz içi reklam, pop-up ve zararlı alan adı filtreleme sunan hafif bir yardımcı yazılımdır. Uzak VPN sunucuları veya çekirdek (kernel) sürücüsü kullanmadan doğrudan cihazınızda çalışır.

Bu depoda yalnızca derlenmiş genel sürümler ve SHA-256 doğrulama özetleri paylaşılır; uygulamanın kaynak kodu gizli tutulur.

### İndirme ve Kurulum

- **Windows (10 / 11 · x64 / x86):** [`AtikDPI-Setup-v2.9.10.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.10.exe) (~707 KB) dosyasını indirip çalıştırın (yönetici izni gerekmez). Yeni sürümleri ayarlarınızı kaybetmeden **Ayarlar -> Güncellemeleri denetle** bölümünden doğrudan yükleyebilirsiniz.
- **Linux (x64):**
  ```bash
  curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Linux-x64-v2.9.10.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
  ```
- **macOS (Apple Silicon):** [`AtikDPI-macOS-v2.9.10.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-macOS-v2.9.10.zip) arşivini indirip `Atik DPI.app` dosyasını **Applications** klasörüne taşıyın (ilk açılışta uyarı çıkarsa sağ tık -> **Aç** veya `xattr -cr "/Applications/Atik DPI.app"` komutunu kullanın).
- **Android (5.0 – 16 / API 21–36):** [`AtikDPI-Android-v2.9.10.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Android-v2.9.10.apk) dosyasını indirip kurun (istenirse tarayıcı/dosya yöneticisi için yükleme izni verin). Uygulama içindeki **Ayarlar -> Güncellemeleri denetle** düğmesiyle ayarlarınızı koruyarak yerinde güncelleyebilirsiniz.

### Genel Özellikler

- **Yerel Bağlantı İşleme:** Web gezintisi, medya ve topluluk platformları için standartlara uygun yerel bağlantı düzenleme.
- **Yerleşik Şifreli DNS (DoH):** Ağ yapısına uygun şifreli DNS (Cloudflare Security, AdGuard, Mullvad, Quad9, Google) ile düşük gecikmeli çözümleme.
- **Cihaz İçi Reklam, Pop-Up ve Zararlı Filtresi:** Reklam ağlarını, izleyicileri, pop-up yönlendirmelerini, kimlik avı (phishing), madenci ve zararlı alan adlarını cihaz üzerinde durdurur; özel beyaz/kara liste ve Roblox bildirim ayarı sunar.
- **Tüm Cihazlarda Güvenli Koruma:** Android (5.0–16) ve iOS'ta yalnızca cihaz içi yerel VPN arabirimiyle çalışır; bankacılık, e-Devlet ve temel sistem portallarını otomatik korur.
- **4 Dil & Hafif Çalışma:** Türkçe, English, Français, Русский arayüz; boşta neredeyse sıfır işlemci ve yaklaşık 21 MB bellek tüketimi.

### Sıkça Sorulan Sorular

- **Uzak VPN sunucusu var mı, IP adresim değişir mi?** Hayır. Tüm işlemler yerel cihazınızda gerçekleşir ve IP adresiniz değişmez.
- **Gezinti geçmişi veya DNS sorguları kaydediliyor mu?** Kesinlikle hayır.
- **Windows SmartScreen uyarısı çıkarsa ne yapmalıyım?** Açılan pencerede **Ek bilgi -> Yine de çalıştır** seçeneğini kullanabilirsiniz.

### Dosya Bütünlüğü (SHA-256)

```powershell
Get-FileHash .\AtikDPI-Setup-v2.9.10.exe -Algorithm SHA256
```

`v2.9.10` (`AtikDPI-Setup-v2.9.10.exe`) beklenen özeti:
`dcc1c1a6161f30628623b6c5c5faabf50ab4f3f3c1358c00fb98dddd24c6ed2d`

### Yasal Bilgilendirme, Gizlilik ve Marka

- **Marka Hakları:** `Atik DPI™` ve `Yiğit Atik™` ticari markaları Yiğit Atik'e aittir (© 2026 Yiğit Atik™). Uyumluluk amacıyla anılan üçüncü taraf isimleri kendi hak sahiplerine aittir; herhangi bir resmi bağ veya onay ima etmez.
- **Genel Amaçlı Kullanım ve Kullanıcı Sorumluluğu:** Atik DPI; kullanıcının kendi cihazında çalışan genel amaçlı yerel ağ yapılandırma ve giden trafik filtreleme aracıdır. Yazılımın kurulumu ve kullanımının yürürlükteki yerel mevzuata, ağ kurallarına ve üçüncü taraf hizmet koşullarına uygunluğu tamamen kullanıcının sorumluluğundadır.
- **Garanti Reddi ve Sorumluluk Sınırı:** Yazılım yalnızca kişisel kullanım için **"OLDUĞU GİBİ"** sunulur; açık veya zımni hiçbir garanti verilmez. Yiğit Atik™; yazılımın kullanımından doğabilecek hiçbir doğrudan/dolaylı zarardan, hizmet kesintisinden veya hesap yaptırımından sorumlu tutulamaz.
- **Gizlilik (KVKK / GDPR):** Tarayıcı geçmişiniz, ziyaret ettiğiniz adresler, DNS sorgularınız veya dosyalarınız asla toplanmaz. Yalnızca temel teknik erişim ve oturum durumu mesaj başına `HKDF-SHA256` + `AES-256-GCM` ile şifrelenerek `TLS 1.2/1.3` üzerinden iletilebilir.
- **Güncelleme ve Koruma:** Güncellemeler HTTPS üzerinden `update.json` ve `SHA-256` özetiyle doğrulanır. Tersine mühendislik, decompile, bellek müdahalesi veya yetkisiz yeniden dağıtım yasaktır — bağlayıcı koşullar için [`LICENSE`](LICENSE) dosyasına bakın.

---

## Описание и установка на русском

**Atik DPI™ (`v2.9.10 LTS`)** (**Yiğit Atik™**) — лёгкая локальная утилита для оптимизации сетевых подключений, шифрованного DNS (DoH) и локальной блокировки рекламы, всплывающих окон, фишинга и вредоносных доменов на **Windows 10/11**, **Linux**, **macOS**, **Android (5–16)** и **iOS**. Работает полностью на вашем устройстве без удалённых VPN-серверов и драйверов ядра.

В этом репозитории публикуются только готовые сборки и контрольные суммы SHA-256; исходный код хранится в приватном репозитории.

### Скачивание и установка

- **Windows (10 / 11 · x64 / x86):** Скачайте и запустите [`AtikDPI-Setup-v2.9.10.exe`](https://raw.githubusercontent.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/main/releases/AtikDPI-Setup-v2.9.10.exe) (~707 КБ), права администратора не требуются. Последующие обновления ставятся прямо из приложения (**Настройки -> Проверить обновления**).
- **Linux (x64):**
  ```bash
  curl -fsSL https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Linux-x64-v2.9.10.tar.gz -o /tmp/atik.tar.gz && tar -xzf /tmp/atik.tar.gz -C /tmp && bash /tmp/atik-dpi-linux/install.sh
  ```
- **macOS (Apple Silicon):** Скачайте архив [`AtikDPI-macOS-v2.9.10.zip`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-macOS-v2.9.10.zip) и перенесите `Atik DPI.app` в папку **Программы (Applications)** (при первом запуске выберите ПКМ -> **Открыть** или выполните `xattr -cr "/Applications/Atik DPI.app"`).
- **Android (5.0 – 16 / API 21–36):** Скачайте и установите [`AtikDPI-Android-v2.9.10.apk`](https://github.com/YigitAtik41/YigitAtik41-Atik-DPI-Releases/releases/download/v2.9.10/AtikDPI-Android-v2.9.10.apk). Обновляется внутри приложения через **Настройки -> Проверить обновления** с сохранением всех настроек.

### Основные возможности

- **Локальная обработка пакетов:** Настройка сетевых соединений в соответствии со стандартами для браузеров, медиа и общения без лишнего пинга.
- **Встроенный шифрованный DNS (DoH):** Профили для провайдеров (включая Россию, СНГ и Турцию) и поддержка Cloudflare Security, AdGuard, Mullvad, Quad9, Google.
- **Локальный AdBlock и защита от угроз:** Блокировка рекламы, трекеров, pop-up редиректов, фишинга, криптомайнеров и вредоносных сайтов на устройстве; белый и чёрный списки, а также настройка окон Roblox.
- **Безопасность на смартфонах:** На Android (5–16) и iOS работает через локальный интерфейс VPN устройства, не меняя IP и исключая банковские приложения и госсервисы.
- **4 языка и малый вес:** Русский, Türkçe, English, Français; около 21 МБ памяти и почти нулевая нагрузка в простое.

### Частые вопросы

- **Меняется ли мой IP-адрес и есть ли удалённый VPN?** Нет. Вся обработка происходит локально на устройстве, IP-адрес остаётся прежним.
- **Собирается ли история сайтов или DNS-запросы?** Никогда. История браузера, URL и файлы не собираются и не отправляются.

### Правовая информация, конфиденциальность и товарные знаки

- **Товарные знаки:** `Atik DPI™` и `Yiğit Atik™` являются товарными знаками Yiğit Atik (© 2026 Yiğit Atik™). Сторонние названия указаны исключительно для совместимости и не подразумевают аффилированности.
- **Законное личное использование и отказ от гарантий:** Программа предназначена только для личного законного использования в качестве универсального сетевого инструмента и локального фильтра. Предоставляется **«КАК ЕСТЬ» (AS IS)** без гарантий; пользователь несёт полную ответственность за соблюдение законодательства своей страны и условий провайдера.
- **Конфиденциальность и защита:** Минимальный технический статус сессии шифруется по схеме `HKDF-SHA256` + `AES-256-GCM` поверх `TLS 1.2/1.3`; пакеты обновлений проверяются по `SHA-256`. Обратная разработка, декомпиляция и несанкционированное распространение запрещены. Полные условия: [`LICENSE`](LICENSE).
