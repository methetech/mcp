# GDP İndirme ve Kurulum — Windows, macOS ve Linux

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/indir  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/download](../../en/reference/gdp-download.md)  
> **MCP `doc_id`:** `gdp-download` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

Windows (Store/winget), macOS (DMG/install.sh) ve Linux (.deb/install.sh) için resmi GDP v1.0.13.0 indirme linkleri, kurulum komutları ve SSS.

---

Git Diff Patcher (GDP) **Windows**, **macOS (Apple Silicon)** ve **Linux (x86_64)** için yerel paketler sunar. Güncel kararlı sürüm: **v1.0.13.0**.

## Windows (GDP Desktop + Node)

- **Microsoft Store:** [Microsoft Store’da Aç](https://apps.microsoft.com/detail/9NFZG9ZRZ1Z0) (Ürün Kimliği: `9NFZG9ZRZ1Z0`)
- **WinGet Komutu:** `winget install 9NFZG9ZRZ1Z0`
- **Web Yükleyici:** https://get.microsoft.com/installer/download/9NFZG9ZRZ1Z0?referrer=appbadge&cid=methetech_web
- **Gereksinim:** Windows 10 (derleme 19041+) veya Windows 11. Tam yerel Win32 çalışma alanı (`Ana Sayfa`, `İncele`, `Ayarlar`), `gdp` CLI ve otomatik Store güncellemelerini içerir.

## macOS (Apple Silicon arm64 — macOS 13+)

- **Tek Satır Terminal Kurulumu (SHA-256 doğrulamalı):** `curl -fsSL https://methe.tech/gdp/downloads/macos/install.sh | bash`
- **İmzalı DMG Paketi:** https://methe.tech/gdp/downloads/macos/latest-arm64.dmg
- **TAR.GZ Arşivi:** https://methe.tech/gdp/downloads/macos/latest-arm64.tar.gz
- **Yüzeyler:** Yerel macOS Menü Çubuğu uygulaması + `gdp` CLI + Seatbelt çekirdek yalıtımı; görsel farklar, terminal ve ayarlar için **GDP Web** (`https://gdp.methe.tech`).

## Linux (x86_64)

- **Tek Satır Terminal Kurulumu (SHA-256 doğrulamalı):** `curl -fsSL https://methe.tech/gdp/downloads/linux/install.sh | bash`
- **Debian / Ubuntu (.deb):** https://methe.tech/gdp/downloads/linux/latest-amd64.deb
- **TAR.GZ Arşivi:** https://methe.tech/gdp/downloads/linux/latest-x86_64.tar.gz
- **Yüzeyler:** Yerel Sistem Tepsisi + `systemd --user` servisi + `gdp` CLI + bubblewrap çekirdek yalıtımı; görsel çalışma alanı için **GDP Web** (`https://gdp.methe.tech`).

## Makine Okunabilir Sürüm Uç Noktaları

- **Windows Store Sürüm API:** https://methe.tech/api/gdp/store-release
- **Çapraz Platform Sürüm Manifesti:** https://methe.tech/gdp/downloads/cross-platform.json

## Sıkça Sorulan Sorular

Windows için GDP Desktop kurulumu, Microsoft Store imzası, winget komutu, otomatik güncellemeler ve macOS/Linux durumu hakkında yanıtlar.

### Doğrudan Windows yükleyicisi ile Microsoft Store üzerinden indirme arasında fark var mı?

Her iki seçenek de aynı ürün için kullanılabilir imzalı Microsoft Store paketini (MetheTech.GDP, Ürün Kimliği 9NFZG9ZRZ1Z0) kurar. Doğrudan indirme, tarayıcıdan çıkmadan kurulum başlatan Microsoft’un resmi web yükleyicisini (GDP Installer.exe) indirir; Microsoft Store düğmesi ise doğrudan mağaza sayfasını açar.

### GDP Desktop imzalı mı, Windows güvenlik uyarısı gösterirse ne yapmalıyım?

GDP Desktop Microsoft Store üzerinden imzalı MSIX paketi olarak dağıtılır. Windows paket imzasını doğrular; güvenlik uyarıları cihaz ve politikaya göre değişebilir. Yayıncıyı ve resmi indirme kaynağını doğrulayın; beklenmedik uyarıyı atlamayın.

### GDP Desktop uygulamasını PowerShell veya Windows Terminal üzerinden winget ile kurabilir miyim?

Evet. Windows Terminal veya PowerShell ekranında "winget install 9NFZG9ZRZ1Z0" komutunu çalıştırarak resmi Microsoft Store MSIX sürümünü doğrudan komut satırından kurabilirsiniz.

### GDP Desktop hangi Windows sürümlerinde çalışır?

GDP Desktop, 64-bit (x64) Windows 10 sürüm 2004 (derleme 19041) ve üzeri sistemlerle Windows 11 destekler. Güncel paket boyutu için İndirme sayfasına veya Microsoft Store’a bakın; web yükleyicisinin ve tam paketin boyutları farklıdır.

### Kurulumdan sonra GDP Desktop güncellemeleri nasıl alınır?

Microsoft Store imzalı MSIX güncellemelerini cihazın Store ayarlarına ve dağıtım durumuna göre yönetir. Native Windows arayüzünde Updates & Inbox → Check for Updates ile sürüm durumunu inceleyin ve sunuluyorsa Microsoft Store’u açın. Güncellemeden sonra kurulu sürümü doğrulayın.

### GDP Desktop için macOS veya Linux uygulaması çıktı mı?

Evet. GDP Node artık Windows’un yanında macOS (Apple Silicon arm64, macOS 13+) ve Linux (x86_64 .deb ve bağımsız .tar.gz) için de indirilebilir. macOS ve Linux paketleri; hafif yerel Menü Çubuğu / D-Bus sistem tepsisi, işletim sistemi Keychain / Secret Service kimlik depolaması, Seatbelt / bubblewrap çekirdek yalıtımı, gdp CLI ve GDP Web (gdp.methe.tech) kontrol arayüzünü içerir. macOS Apple Silicon sürümü şu an ad-hoc imzalı olduğundan, tarayıcı karantina uyarısıyla karşılaşmamak için tek satırlık Terminal kurulumu önerilir.

### GDP Desktop indirmek ve kullanmak için ücretli plan gerekir mi?

Hayır. GDP Desktop ücretsiz indirilir. GDP Free ($0/ay) ile yerel depo inceleme, Patch Doctor yama doğrulama ve onay politikanız altında terminal kontrolleri yapılabilir. Yerel kullanım için hesap gerekmez; hesaba bağlı güncel bağlantı limitleri için Fiyatlandırma sayfasına bakın.
