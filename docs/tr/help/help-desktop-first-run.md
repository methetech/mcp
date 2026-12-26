# GDP’yi ilk kez başlatın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktop-ilk-acilis/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/start-gdp-desktop-for-the-first-time/](../../en/help/help-desktop-first-run.md)  
> **MCP `doc_id`:** `help-desktop-first-run` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Yerel bir depo veya klasör ve salt okunur durum kontrolüyle başlayın; oturum açmak Windows, macOS veya Linux düğümünüzü GDP Web’e ve uzak yapay zekâ istemcilerine bağlar.

---

## Platformunuzda GDP’yi başlatın

- **Windows:** Başlat menüsünden **Git Diff Patcher** uygulamasını açın. Workspaces, Account, Health & Diagnostics ve Updates kartlarını tek ekranda toplayan birleşik **Home** sayfası açılır.
- **macOS (Apple Silicon) ve Linux:** Uygulamalardan GDP’yi başlatın veya arka plan servisini çalıştırın (`gdp doctor` sağlık durumunu doğrular). Servis durumunu görmek, oturum açmak ve çalışma alanlarını yönetmek için native **Menü Çubuğu** (macOS) veya **Sistem Tepsisi** (Linux) menüsünü kullanın; tam tarayıcı çalışma alanı için **[GDP Web](https://gdp.methe.tech)** adresini açın.

## Yerel veya hesaplı modu seçin

Yerel depo çalışması için Me the Tech hesabı gerekmez—Windows **Home** ekranında doğrudan yerelde çalışmak için **Continue without Account** seçeneğini kullanabilirsiniz.

**[GDP Web](https://gdp.methe.tech)** veya uzak bir yapay zekâ istemcisinin (ChatGPT, Claude ya da başka bir MCP istemcisi) bilgisayarınıza ulaşmasını istediğinizde Windows’ta **Home → Account**, macOS ve Linux’ta Menü Çubuğu / Sistem Tepsisi üzerinden **Sign In** seçin (veya `gdp login` çalıştırın). Me the Tech hesabınızla tarayıcı OAuth akışını tamamlayın ve yerel düğümünüzün temiz biçimde bağlanması için `gdp://` devir onayını kabul edin. İstemci kurulumu için [genel MCP bağlantı kılavuzuna](https://mcp.methe.tech/tr/gdp/mcp) bakın.

## Bir deneme deposu veya klasörü açın

Windows’ta **Inspect** sayfasına geçin, depo sekme çubuğundaki **+** düğmesine tıklayıp **Add Workspace Folder** ile bir deneme Git deposunu—hatta `git init` çalıştırmadan önce normal bir proje klasörünü—onaylayın. macOS ve Linux’ta Menü Çubuğu / Sistem Tepsisinden **Add Workspace** seçin, terminalde `gdp repo approve <yol>` çalıştırın veya GDP Web’den klasör yönetin. Üretim sırları veya kaybedilmemesi gereken dosyalar içermeyen bir deneme deposuyla başlayın.

Bir yapay zekâ istemcisini bağladıktan sonra kullanılabilir düğümleri ve depoları listeleyip tam cihazı ve çalışma alanını açıkça seçin—araç keşfi hedefi kendiliğinden seçmez.

## İlk oturumu doğrulayın

Salt okunur bir `git_status` kontrolüyle başlayın ve onayladığınız deneme çalışma alanını döndürdüğünü doğrulayın. Ardından beklenen çıktısını bildiğiniz basit bir doğrulama komutu (örneğin `git diff --check`) çalıştırıp herhangi bir değişiklik uygulamadan önce sonucu **Inspect** veya **GDP Web** üzerinden inceleyin.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Başlat menüsünden GDP Desktop’ı açın; yerel/hesapsız inceleme için **Hesapsız Devam Et**, GDP Web ve çoklu cihaz senkronizasyonu için **Giriş Yap** seçeneğini belirleyin.
- Windows düğümünüz oturum açıp çevrimiçi olduğunda GDP Web Genel Bakış karşılığını görmek için yukarıdaki görseli kaydırın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Menü Çubuğu çalışma zamanını başlatmak için Uygulamalar’dan **Git Diff Patcher**’ı açın ve Mac’inizi bağlamak için **Giriş Yap (Sign In)** seçeneğine tıklayın (veya `gdp login` çalıştırın).
- Menü Çubuğundan **GDP Web**’i (`gdp.methe.tech`) açıp Mac düğümünüzün Çevrimiçi göründüğünü doğrulayın.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Kullanıcı servisinin aktif olduğunu doğrulayın (`systemctl --user status gdp-node`) ve Sistem Tepsisi veya `gdp login` ile giriş yapın (ya da `gdp status` ile yerel modu kullanın).
- Linux iş istasyonunuzun Çevrimiçi ve senkronize olduğunu doğrulamak için **GDP Web**’i (`gdp.methe.tech`) açın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
