# GDP’yi Windows, macOS ve Linux’ta kurun ve güncelleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktopu-windowsta-kurmak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/install-gdp-desktop-on-windows/](../../en/help/help-desktop-installation.md)  
> **MCP `doc_id`:** `help-desktop-installation` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

GDP; Windows (Microsoft Store MSIX), macOS Apple Silicon (.dmg, .tar.gz, install.sh) ve Linux x86_64 (.deb, .tar.gz, install.sh) için yerel paketler sunar. Cihazınızda gerçekten kurulu olan sürümü her zaman doğrulayın.

---

## Sistem gereksinimlerini ve platform paketlerini doğrulayın

Git Diff Patcher (GDP), üç ana masaüstü işletim sistemi için de yerel çalışma zamanı sunar. Eski bir makaledeki sabit değerler yerine güncel sürüm, paket boyutu ve SHA-256 doğrulama bilgileri için [GDP İndirme sayfasına](https://mcp.methe.tech/gdp/indir?auto=0) bakın:

- **Windows (x64):** Windows 10 derleme 19041 ve üzeri veya Windows 11. Native GDP Desktop çalışma alanını, yerel GDP Node servisini ve `gdp` CLI aracını içeren imzalı Microsoft Store MSIX paketi (`9NFZG9ZRZ1Z0`) olarak dağıtılır.
- **macOS (Apple Silicon arm64):** M1–M4 işlemcili Mac’lerde macOS 13 ve üzeri. `.dmg`, `.tar.gz` veya SHA-256 doğrulamalı Terminal yükleyicisi (`install.sh`) ile native Menü Çubuğu uygulaması ve yerel GDP Node servisi olarak kurulur; tam görsel inceleme, terminal ve cihaz ayarları için [GDP Web](https://gdp.methe.tech) ile birlikte çalışır.
- **Linux (x86_64):** `.deb` paketi, `.tar.gz` arşivi veya SHA-256 doğrulamalı `install.sh` yükleyicisi ile `systemd --user` servisi, isteğe bağlı sistem tepsisi göstergesi, `gdp` CLI ve tam [GDP Web](https://gdp.methe.tech) çalışma alanı desteği sunar.

İndirme sayfasını GDP’nin zaten çalıştığı bir cihazda açtığınızda sayfa gereksiz bir indirme başlatmak yerine yerel kurulu sürümünüzü algılar. Daha yeni bir sürüm varsa indirmeyi otomatik başlatmadan açık güncelleme seçenekleri (Microsoft Store veya yükleyici bağlantısı gibi) sunar.

## Resmî kurulum kanalını seçin

**Windows:** Ürün kimliği `9NFZG9ZRZ1Z0` olan [Microsoft Store kaydını](https://apps.microsoft.com/detail/9NFZG9ZRZ1Z0) açın, İndirme sayfasındaki resmî Microsoft web yükleyicisini kullanın veya Windows Terminal ya da PowerShell’de şu komutu çalıştırın:

~~~powershell
winget install 9NFZG9ZRZ1Z0
~~~

Küçük web yükleyicisi resmî Store MSIX paketinin kurulumunu başlatır; paketin kendisi değildir. GDP kurulu olmayan bir Windows cihazında İndirme sayfası kısa bir geri sayım gösterebilir; bunu iptal edebilir veya `?auto=0` parametresiyle kapatabilirsiniz.

**macOS (Apple Silicon) ve Linux (x86_64):** İndirme sayfasındaki SHA-256 doğrulamalı tek satırlık yükleyiciyi çalıştırın:

~~~bash
# macOS (Apple Silicon)
curl -fsSL https://methe.tech/gdp/downloads/macos/install.sh | bash
# Linux (x86_64)
curl -fsSL https://methe.tech/gdp/downloads/linux/install.sh | bash
~~~

Alternatif olarak doğrudan İndirme sayfasından resmî `.dmg` (macOS), `.deb` (Debian/Ubuntu) veya `.tar.gz` arşivini indirebilirsiniz. Doğrudan `.dmg` paketi App Store noter onaylı değil ad-hoc imzalı olduğundan elle sürüklemede macOS Gatekeeper ilk açılışta onay isteyebilir; doğrulamalı `install.sh` betiği kurulum ve doğrulamayı sorunsuz tamamlar. Doğrulanmamış kaynaklardan paket kurmayın ve beklenmedik bir uyarıyı atlamak için sistem güvenlik kontrollerini kapatmayın.

## Kurulu paketi doğrulayın

**Windows**’ta Başlat menüsünden Git Diff Patcher’ı açın ve kurulu sürümü sol alt kenar çubuğu altbilgisinde, **Home → Updates** bölümünde veya Microsoft Store paket bilgilerinde doğrulayın.

**macOS** ve **Linux**’ta Menü Çubuğu veya Sistem Tepsisi durum menüsünü açın ya da terminalde `gdp version` ve `gdp doctor` komutlarını çalıştırın. Yapay zekâ istemcisi bağlamadan veya [GDP Web](https://gdp.methe.tech) açmadan önce yerel Node servisinin çalıştığını doğrulayın. Web sitesinde görünen bir sürüm, cihazınızın o paketi aldığına dair kanıt değildir.

GDP Free, Me the Tech hesabı olmadan yerel kullanımı destekler. [İlk açılış kılavuzu](https://methe.tech/yardim/gdp/gdp-desktop-ilk-acilis/) GDP’yi başlatıp ilk deponuzu onaylama adımlarını anlatır.

## Kurulum veya güncelleme sorununu giderin

**Windows**’ta imzalı MSIX güncellemelerini Store dağıtım takvimine göre Microsoft Store yönetir. **Home → Updates → Check for Updates** yolunu kullanın ve sunuluyorsa Microsoft Store bağlantısını açın. Store paketini başka kanalın güncelleyicisiyle değiştirmeye çalışmayın veya kademeli dağıtımı zorlamak için uygulamayı tekrar tekrar kaldırıp kurmayın.

**macOS** ve **Linux**’ta Menü Çubuğu veya Sistem Tepsisinden **Check for Updates** çalıştırın (veya `gdp update check` komutunu kullanın), ardından resmî `install.sh` komutunu yeniden çalıştırarak ya da İndirme sayfasından en son `.dmg` veya `.deb` paketini kurarak güncelleyin. Hangi işletim sisteminde olursanız olun güncelleme veya sorun giderme öncesinde depo değişikliklerinizi koruyun ve devam eden bir yama ya da yayın işi olmadığından emin olun.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Windows 10 (19041+) veya Windows 11’de Microsoft Store (`winget install 9NFZG9ZRZ1Z0`) ya da imzalı MSIX paketiyle kurun.
- Hem yerel Win32 GDP Desktop çalışma tezgâhını (`Ana Sayfa`, `İncele`, `Ayarlar`) hem de otomatik Store güncellemeli yerel `gdp` CLI/Node çalışma zamanını birlikte kurar.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Apple Silicon (M1–M4, macOS 13+) üzerinde `mcp.methe.tech/gdp/indir` sayfasındaki imzalı `.dmg` paketini veya SHA-256 doğrulamalı Terminal `install.sh` betiğini kullanın.
- Yerel macOS Menü Çubuğu uygulaması ve `gdp` CLI olarak çalışır; çevrimiçi olduğunda tam görsel İncele, Terminal ve Ayarlar tezgâhı için GDP Web (`gdp.methe.tech`) kullanılır.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux `x86_64` üzerinde `.deb` paketi, `.tar.gz` arşivi veya SHA-256 doğrulamalı `install.sh` betiğiyle kurun.
- Sistem Tepsisi, `systemd --user` servisi ve `gdp` CLI ile çalışır; depoları, farkları ve denetimleri görsel olarak GDP Web (`gdp.methe.tech`) üzerinden yönetirsiniz.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
