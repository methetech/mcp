# GDP’de ilk deponuzu açın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ilk-repositoryyi-acma-ve-hedefleme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/open-and-target-your-first-repository/](../../en/help/help-first-repository.md)  
> **MCP `doc_id`:** `help-first-repository` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Cihazınızda yalnızca hedef depo kökünü onaylayın ve değişiklik yapmadan önce aktif sekme ile uzak istemci hedefini ayrı ayrı doğrulayın.

---

## Bir depoyu veya proje klasörünü onaylayın

- **Windows (GDP Desktop):** **Inspect** ekranını açın, depo sekmelerinin yanındaki **+** düğmesinden **Add Workspace Folder** seçin. Git deposunun kök klasörünü (veya Git başlatılmadan önce normal bir proje klasörünü) onaylayın ve yeni sekme adını **Uncommitted Changes** ile **All Files** görünümlerinden doğrulayın.
- **macOS ve Linux (GDP Node):** Native Menü Çubuğu veya Sistem Tepsisinden **Add Workspace** seçin, terminalde `gdp repo approve <yol>` çalıştırın ya da onaylı klasörleri doğrudan **[GDP Web](https://gdp.methe.tech)** içinden ekleyip kaldırın.

> İlk denemede ayrı bir test deposu kullanın. İlgisiz projeleri de barındıran geniş bir üst klasör yerine her zaman doğrudan hedef projenin kökünü onaylayın.

## İş istemeden önce hedefi doğrulayın

1. GDP Desktop veya GDP Web içinde diff yapıştırmadan, yama uygulamadan ya da terminal komutu çalıştırmadan önce doğru depo sekmesinin aktif olduğunu doğrulayın.
2. Bağlı bir yapay zekâ istemcisinden çalışırken `list_gdp_nodes` ve `list_repos` ile cihazları ve depoları listeleyip düzenleme veya kontrol istemeden önce tam cihazı ve depoyu açıkça seçin.

## Proje değiştirince hedefi yeniden kontrol edin

Sekme değiştirmek yerel görünümünüzü değiştirir, ancak bağlı yapay zekâ istemcisi kendi aktif cihaz ve depo seçimini ayrıca tutar. Proje değiştirdiğinizde, bir çalışma alanını kapatıp yeniden açtığınızda veya cihaz değiştirdiğinizde yeni iş göndermeden önce aktif hedefi tekrar doğrulayın.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Yerel bir Git deposunu onaylamak ve kararlı `repo_id` atamak için Ana Sayfa’da **Depo Ekle...** veya İncele’de **`+`** (`Ctrl+O`) tuşuna basın.
- GDP Desktop’ta onaylanan depo anında GDP Web İncele ekranında da görünür (yukarıda sağa geçerek karşılaştırın).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- İlk yerel klasörünüzü macOS Menü Çubuğundan (**Depo Ekle / Add Repository...**) veya Terminal’den (`gdp repo approve /depo/yolu`) onaylayın.
- Bu deponun kaydedilmemiş dosyalarını, farklarını ve gelen yamalarını görmek için GDP Web İncele (`gdp.methe.tech/incele`) sayfasını açın.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Sistem Tepsisi veya CLI (`gdp repo approve /depo/yolu`) ile yerel bir depoyu onaylayın ve `gdp repo list` ile doğrulayın.
- Farkları incelemek, seçili commit’leri hazırlamak ve yamaları görsel olarak denetlemek için GDP Web İncele’ye (`gdp.methe.tech/incele`) geçin.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
