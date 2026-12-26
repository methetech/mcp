# GDP Desktop’ta Updates bölümünü kullanın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktop-guncellemeler-ve-gelen-kutusu/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/use-gdp-desktop-updates-and-inbox/](../../en/help/help-desktop-updates-inbox.md)  
> **MCP `doc_id`:** `help-desktop-updates-inbox` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Updates bölümü Windows’ta doğrudan Home sayfasında, macOS ve Linux’ta ise Menü Çubuğu veya Sistem Tepsisinde yer alır. Bildirimler yalnızca Read/Unread durumlarını kullanır ve paket kurulumundan ayrıdır.

---

## Kurulu sürümün durumunu kontrol edin

Native Windows GDP Desktop’ta **Updates**, ayrı bir kenar çubuğu menüsü yerine doğrudan **Home** sayfasının içinde yer alır. Kurulu sürüm numaranız ayrıca sol alt kenar çubuğu altbilgisinde de görünür. Kurulu paketi yayımlanan en güncel sürümle karşılaştırmak için Home içindeki Updates kartında **Check for Updates** seçeneğini kullanın veya güncelleme sunuluyorsa Microsoft Store’u açın. Windows’ta imzalı MSIX paketinin güncellemelerini Microsoft Store yönetir.

macOS ve Linux’ta kurulu düğümü imzalı çoklu platform sürüm manifestosuyla karşılaştırmak için Menü Çubuğu veya Sistem Tepsisindeki **Check for Updates** seçeneğini kullanın ya da terminalde `gdp update check` çalıştırın. Sürüm kontrolü kullanılamıyorsa durum mesajını okuyun ve kanalınızı doğrudan [GDP İndirme sayfasından](https://mcp.methe.tech/gdp/indir?auto=0) doğrulayın. Daha yeni bir sürümün yayımlanması, cihazınızın o paketi kurduğu anlamına gelmez.

## Sürüm notlarını ve bildirimleri okuyun

Home içindeki **Updates** listesi, kategori filtre çubukları veya ayrı duyuru onay kutuları olmadan sürüm notlarını ve operasyonel bildirimleri tek bir sade akışta gösterir. Bir kaydı seçtiğinizde, çevredeki Home yerleşimi kaymadan sürüm notlarını ve ayrıntılarını doğrudan okuyabilirsiniz.

Bir bildirime çift tıklamak kaydı açar ve otomatik olarak **Read** (Okundu) olarak işaretler. Okunmamış bildirimler siz açana veya durumunu değiştirene kadar görsel olarak ayırt edilir.

## Read ve Unread durumlarını yönetin

Bildirimlerde yalnızca iki durum bulunur: **Unread** (Okunmadı) ve **Read** (Okundu). Bir sürüm notunu daha sonra tekrar incelemek üzere işaretlemek veya okundu saymak için listedeki herhangi bir kayda sağ tıklayıp **Mark as Read** ya da **Mark as Unread** seçeneğini kullanabilirsiniz.

Okunmamış bildirimler varken Updates listesinin sağ üst köşesinde tümünü tek tıkla okundu işaretlemek için kompakt bir göz simgesi düğmesi (**Mark all read**) görünür. Tüm bildirimler okunduğunda paneli sade tutmak için bu simge otomatik olarak gizlenir. Microsoft Store veya macOS/Linux yükleyicisiyle güncellemeyi tamamladıktan sonra GDP’yi yeniden açıp kurulu sürümü doğrulayın; bir bildirimi okundu işaretlemek kurulum sonucu değildir.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Ana Sayfa → **Güncellemeler** kurulu sürümü, Microsoft Store kanal durumunu ve sürüm notlarını gösterir; tüm bildirimler okunduğunda **Tümünü Okundu İşaretle** tuşu otomatik gizlenir.
- GDP Web Ayarlar’daki bulut senkronlu güncelleme tercihlerini görmek için sağa kaydırın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS güncellemelerini Menü Çubuğundan (**Güncellemeleri Denetle / Check for Updates**) veya Terminal’de `gdp update check` komutuyla denetleyin; senkronize tercihler için GDP Web Ayarlar → **Güncellemeler** sekmesini kullanın.
- Kurulu sürüm (`v1.0.9.0+`) GDP Web Cihazlar sayfasında cihaz bazında raporlanır.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- `gdp update check` çalıştırın (veya SHA-256 doğrulamalı kurucu / `.deb` paketini güncelleyin) ve GDP Web Ayarlar → **Güncellemeler** sekmesinden sürüm tercihlerini doğrulayın.
- Linux düğümünüzün sürüm bilgisi ve güvenli yeniden başlatma politikası GDP Web ile otomatik senkronize olur.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
