# Inspect’te birden fazla depoyla çalışın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktop-depo-sekmelerini-yonetmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-repository-tabs-in-gdp-desktop/](../../en/help/help-desktop-repository-tabs.md)  
> **MCP `doc_id`:** `help-desktop-repository-tabs` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Windows GDP Desktop’ta canlı depo sekmesini kapatmak onayınızla depo yetkisini kaldırabilir; macOS ve Linux’ta çalışma alanlarını Menü Çubuğu, Sistem Tepsisi, CLI veya GDP Web’den yönetin. Diskteki dosyalar asla silinmez.

---

## Depo sekmelerini açın ve bulun

Windows GDP Desktop’ta Inspect depo sekme çubuğundaki **+** düğmesiyle bir Git deposu kökünü (veya `git init` öncesinde normal bir klasörü) onaylayın. Çok sayıda depo açıkken hedef çalışma alanına hızla ulaşmak için **sekme açılır listesini**, **Ctrl+K** hızlı seçicisini veya sekme çubuğundaki **basılı tutarak kaydırma oklarını** kullanabilirsiniz. Açık herhangi bir depo sekmesinde değişen dosyalar için **Uncommitted Changes**, temiz dosyaları gezmek için **All Files** görünümünü kullanın.

macOS ve Linux’ta depoları Menü Çubuğu veya Sistem Tepsisinden (**Add Workspace**), `gdp repo approve <yol>` komutuyla veya **[GDP Web](https://gdp.methe.tech)** üzerinden ekleyin ve aktif depolar arasında GDP Web’den geçin.

## Sekmeleri değiştirin ve sıralayın

Depoları değiştirmek için sekmeye tıklayın; sırasını düzenlemek için sekmeleri sürükleyin (sekme çubuğu taştığında **kenara sürükleyerek otomatik kaydırma** desteklenir). Inspect her deponun görünümünü, yakınlaştırma ayarını ve terminal durumunu korur. Sekme değiştirmeden önce kaydedilmemiş önemli **Patch Input** metnini kopyalayın ve geçiş sonrasında depo adıyla diff’i doğrulayın. Bağlı MCP istemcisinin seçili çalışma alanını her zaman ayrıca kontrol edin.

## Bir depoyu bilinçli kapatın veya kaldırın

Windows GDP Desktop’ta canlı depo sekmesini kapatmak **Remove Approved Repository** onay penceresini açar. Yalnızca o klasörün GDP onayını kaldırmayı amaçlıyorsanız onaylayın—diskteki dosyalar kesinlikle silinmez. Amacınız yalnızca başka sekmeye geçmekse iptal edin.

macOS ve Linux’ta onaylı bir klasörü Menü Çubuğu / Sistem Tepsisinden, `gdp repo remove <yol>` komutuyla veya **[GDP Web](https://gdp.methe.tech)** içinden kaldırabilirsiniz. Onayın korunduğunu ya da kaldırıldığını varsaymak yerine her zaman onay penceresini okuyup kalan yetkili çalışma alanlarını kontrol edin.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- GDP Desktop’ta üst sekme çubuğu, `Ctrl+PgUp`/`Ctrl+PgDn`, `Ctrl+K` hızlı seçici veya sağ tık sekme menüsüyle depolar arasında anında geçiş yapın.
- GDP Web İncele ekranındaki senkronize depo değiştirici çubuğu (`Ctrl+K`) görmek için sağa kaydırın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Onaylı depoları macOS Menü Çubuğundan (veya `gdp repo approve` / `gdp repo remove`) yönetin; GDP Web’de üst depo sekmeleri veya `⌘K` ile anında geçiş yapın.
- Her depo sekme sırasından bağımsız kararlı `repo_id` kimliğini korur.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Onaylı çalışma alanlarını Sistem Tepsisi veya `gdp repo approve` / `gdp repo remove` ile yönetin; GDP Web’de üst sekme çubuğu veya `Ctrl+K` ile geçiş yapın.
- Çoklu depo geçişlerinde sekme durumu ve değişen dosya listeleri hızlı şekilde korunur.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
