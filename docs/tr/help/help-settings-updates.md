# Güncellemeler ve kanallar ayarları referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ayarlar-guncellemeler-ve-kanallar/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/settings-updates-and-channels/](../../en/help/help-settings-updates.md)  
> **MCP `doc_id`:** `help-settings-updates` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

GDP’nin uygulama içi imzalı sürüm üst verisi ile işletim sistemi paket sahipliğini Microsoft Store MSIX, macOS DMG/arşiv ve Linux .deb/arşiv kurulumlarında nasıl ayırdığını öğrenin.

---

## İki sahipli güncelleme modelini anlayın

Microsoft Store üzerinden dağıtılan Windows kurulumları, paket imzalarını korumak ve çakışan güncelleyicileri önlemek için açık bir görev ayrımı izler:

- **`updates.store_ownership`** — *İki Sahipli Güncelleme ve Bakım Modeli* (`Local Security Policy · Pinned`, varsayılan: `Metadata In-App / Store Installs`). GDP, imzalı sürüm üst verilerini kontrol edip değişiklik notlarını **Ana Sayfa → Güncellemeler ve Gelen Kutusu** alanında gösterir; imzalı MSIX paketini indirme, imza doğrulama ve kurma yetkisi tamamen Windows ve Microsoft Store’a aittir.
- **GDP neden MSIX ikili dosyalarını kendisi değiştirmez:** Store tarafından yönetilen bir paket içinde dışarıdan dosya değiştirmek MSIX bütünlüğünü ve Windows başlangıç kaydını bozar. Windows güncellemelerini her zaman **Microsoft Store → Kitaplık → Güncelleştirmeleri al** yolundan veya Ana Sayfa’daki Store bağlantısından tamamlayın.

## Sürüm bildirimlerini ve boşta güvenli yeniden başlatmayı ayarlayın

**Ayarlar → Güncellemeler (Settings → Updates)** altındaki iki yapılandırılabilir anahtar (`Cloud Sync v1`), sürüm bildirimlerinin nasıl alındığını ve Store dışı yerel işçilerin boşta nasıl yenileneceğini belirler:

- **`updates.check_enabled`** — *Sürüm ve üst veri bildirimlerini kontrol et* (`Cloud Sync v1`, varsayılan: `On`). GDP Core’un Me the Tech üzerinden imzalı sürüm duyurularını, sürüm notlarını ve uyumluluk uyarılarını çekmesini sağlar; böylece yeni Windows, macOS veya Linux derlemelerinden anında haberdar olursunuz.
- **`updates.safe_auto_restart`** — *Boştayken güvenli işçi yeniden başlatmasına izin ver (Doğrudan / Yönetilen)* (`Cloud Sync v1`, varsayılan: `Off`). Store dışı doğrudan kurulumlarda, yalnızca etkin doğrulama işi, yama uygulaması veya ajan oturumu yokken yerel işçilerin sessizce yeniden başlatılmasına izin verir; Windows’u asla yeniden başlatmaz.

> `updates.check_enabled` kapalı olsa bile istediğiniz zaman `gdp version`, `gdp update --check` ve `gdp changelog` komutlarıyla kurulu sürümü ve yayınlanmış sürüm notlarını el ile sorgulayabilirsiniz.

## Windows, macOS ve Linux güncelleme kanallarını karşılaştırın

[GDP İndirme sayfası](https://mcp.methe.tech/gdp/indir) kullanıcı arayüzüdür, imzalı bir üst veri API’si değildir. Windows Store sürüm üst verisi `https://methe.tech/api/gdp/store-release` adresinden; macOS ve Linux paketlerinin SHA-256 değerleri ayrı `https://methe.tech/gdp/downloads/cross-platform.json` manifestinden sunulur. Seçilen paketi ve kanalını ayrı doğrulayın:

- **Windows 10/11 (x64):** Dört haneli imzalı Microsoft Store MSIX paketleri (örneğin `1.0.13.0`, birleşik ~21,3 MB tek çalışma zamanı paketi) olarak dağıtılır; güncellemeler Microsoft Store üzerinden otomatik gelir.
- **macOS Apple Silicon (arm64):** `.dmg` ve `.tar.gz` paketleriyle gelir. Kullanıcı düzeyindeki `install.sh` betiği çalışan `GDPTray`, `GDPControl` ve `GDPNode` süreçlerini temiz biçimde durdurur, `~/Applications/GDP Node.app` paketini günceller, `~/Library/LaunchAgents/tech.methe.gdp-node.plist` tanımını yeniler ve depolarınız ile ayarlarınızı korur.
- **Linux (x86_64):** `.deb` paketi ve `install.sh` içeren `.tar.gz` arşivi olarak dağıtılır. Güncelleme sırasında kullanıcı düzeyindeki `systemd` servisi (`gdp-node.service`) durdurulur, `~/.local/opt/gdp` altındaki ikili dosyalar yönetici yetkisi (root) gerekmeden yenilenir ve servis tekrar başlatılır.

> **Yüzey:** `desktop` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-30
