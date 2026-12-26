# GDP depomu göremiyor

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-repositorymi-goremiyor/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/gdp-cant-see-my-repository/](../../en/help/help-repository-not-visible.md)  
> **MCP `doc_id`:** `help-repository-not-visible` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Onaylanmamış yerel depo ile uzak istemcinin başka bir cihazı veya çalışma alanını hedeflemesini birbirinden ayırın.

---

## Yerel GDP düğümünün çalıştığını ve bağlı olduğunu doğrulayın

1. **Windows**’ta deponun bulunduğu bilgisayarda GDP Desktop’ı açın ve **Home → Health & Diagnostics** (Core, Node ve Transport durumu) ile **Home → Account** kartlarını kontrol edin.
2. **macOS** veya **Linux**’ta native Menü Çubuğu ya da Sistem Tepsisi göstergesine bakın veya terminalde `gdp doctor` ve `gdp status` çalıştırın. Uzak MCP erişiminde yapay zekâ istemcinizle aynı Me the Tech hesabında oturum açtığınızdan emin olun.

## Depoyu o cihazda onaylayın

1. **Windows**’ta **Inspect** ekranını açın, depo sekmelerinin yanındaki **+** düğmesinden **Add Workspace Folder** seçin, hedef Git deposu kökünü (veya proje klasörünü) onaylayın ve yeni sekmenin açıldığını doğrulayın.
2. **macOS** veya **Linux**’ta klasörü Menü Çubuğu / Sistem Tepsisinden (**Add Workspace**) ekleyin, terminalde `gdp repo approve <yol>` çalıştırın veya **[GDP Web](https://gdp.methe.tech)** üzerinden onaylı klasörleri yönetin. VS Code ya da başka bir editörde açık olan bir klasör siz açıkça onaylamadıkça GDP’de görünmez.

## Uzak çalışma alanı listesini yenileyin

1. Bağlı yapay zekâ istemcinizde (veya GDP Web’de) araç keşfini yenileyin, kullanılabilir düğümleri (`list_gdp_nodes`) ve depoları (`list_repos`) listeleyin, ardından tam cihazı ve depo çalışma alanını seçin.
2. Cihaz değiştirdikten, yeni klasör ekledikten veya GDP Node’u yeniden başlattıktan sonra seçili hedef eski görünüyorsa bu adımı tekrarlayın.

## Dosya değiştirmeden önce hedefi kontrol edin

1. Yapay zekâ istemcinizde seçili cihaz adını ve depo yolunu Inspect veya GDP Web’deki onaylı çalışma alanıyla karşılaştırın.
2. Salt okunur bir `git_status` isteğiyle başlayın. Depo hâlâ görünmüyorsa düğüm heartbeat durumunun taze olduğunu, doğru cihaz kimliğini seçtiğinizi ve klasörün hâlâ onaylı olduğunu kontrol edin. Hedef çalışma alanı net biçimde görünene kadar yama göndermeyin.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Yerelde iki noktayı doğrulayın: (1) Ana Sayfa **Node: Running (Düğüm Çalışıyor)** ve **Connected (Bağlı)** gösteriyor mu, (2) hedef depo **İncele** içinde onaylı sekme olarak açık mı?
- Yapay zekâ istemcisinin doğru Windows düğümünü seçtiğini doğrulamak için sağa kaydırıp GDP Web Cihazlar görünümüne bakın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS Menü Çubuğunun Çevrimiçi gösterdiğini kontrol edin ve klasörün bu Mac’te onaylı olduğunu doğrulamak için `gdp repo list` çalıştırın.
- Yapay zekâ oturumunun başka bir cihaz yerine Mac düğümünüzü hedeflediğini GDP Web **Cihazlar** ekranından doğrulayın.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- `gdp status` ve `gdp repo list` çalıştırın (eksik klasörleri `gdp repo approve <yol>` ile onaylayın) ve `systemd --user` servisinin çalıştığını doğrulayın.
- Linux düğümünün Çevrimiçi olduğunu ve beklenen onaylı depo sayısını raporladığını GDP Web **Cihazlar** sayfasından kontrol edin.

> **Yüzey:** `desktop` · **Kategori:** `troubleshooting` · **Kaynak Doğrulama:** 2026-12-07
