# Genel ve görünüm ayarları referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ayarlar-genel-ve-gorunum/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/settings-general-and-appearance/](../../en/help/help-settings-general.md)  
> **MCP `doc_id`:** `help-settings-general` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-26

GDP Desktop ve bağlı Bulut Eşitleme (Cloud Sync v1) profillerindeki tüm Genel ayar anahtarları, varsayılan değerler, seçenekler ve kapsam rozetleri.

---

## Sahiplik ve eşitleme rozetlerini anlayın

GDP Desktop içindeki her ayarın yanında, değişikliğin bağlı hesabınızla mı eşitlendiğini yoksa yerel makinede mi sabitlendiğini gösteren açık bir sahiplik rozeti yer alır:

- **Cloud Sync v1 (Hesap/Cihaz):** Yerel olarak kaydedilir ve GDP Core çevrimiçi olduğunda bağlı Me the Tech hesabınızla eşitlenir. Cihazlar arası eşitleme için bağlı hesap gerekir.
- **Local Policy (Kalıcı Yerel Politika):** Yalnızca mevcut cihazın yerel yapılandırmasında (`settings.json`) saklanır ve GDP Web üzerinden uzaktan zayıflatılamaz.
- **Local Security Policy (Sabit Güvenlik Politikası):** Çalışma alanı güvenliğini ve işletim sistemi güncelleme kurallarını korumak için yerel çalışma zamanının değiştirilemez biçimde uyguladığı güvenlik kuralıdır.

> Tüm 8 kategoriyi ayar başlığına, anahtar adına (örneğin `general.appearance`) veya açıklamaya göre anında filtrelemek için **Ayarlar (Settings)** ekranının sağ üst köşesindeki arama kutusunu kullanın.

## Dil, tema ve tipografiyi yapılandırın

**Ayarlar → Genel (Settings → General)** ekranının üst bölümü, yama veya yürütme davranışını etkilemeden görünüm ve okunabilirlik tercihlerini yönetir:

- **`general.language`** — *Arayüz Dili (Interface Language)* (`Cloud Sync v1`, varsayılan: `English`). Seçenekler: `English`, `Turkish (Web / Synced)`. GDP Web üzerinde Türkçe ve İngilizce dil tercihini eşitler; yerel Windows Desktop arayüzü şu an İngilizce v1 olarak çalışırken hesap tercihinizi korur.
- **`general.appearance`** — *Görünüm Teması (Appearance Theme)* (`Cloud Sync v1`, varsayılan: `System (Follow Windows)`). Seçenekler: `System (Follow Windows)`, `Light (White & Black)`, `Dark (True Black)`, `Colored (Mineral Edition)`. Windows açık/koyu modunu dinamik izler veya tüm panellerde, iletişim kutularında ve sözdizimi renklendirmeli fark önizlemelerinde seçili paleti sabitler.
- **`general.text_size`** — *Metin Boyutu (Text Size)* (`Cloud Sync v1`, varsayılan: `Default (100%)`). Seçenekler: `Default (100%)`, `Compact Text (92%)`, `Large Text (112%)`. Yoğunluk ve yazı tipinden bağımsız olarak metin yüksekliğini Windows DPI ölçeğiyle uyumlu biçimde ayarlar.
- **`general.font_family`** — *Arayüz Yazı Tipi (Interface Font Family)* (`Cloud Sync v1`, varsayılan: `Classic (Default Utility)`). `Classic (Default Utility)`, `Segoe UI` ve sistemde kurulu olduğu doğrulanan uyumlu Windows yazı tiplerini sunar.
- **`general.ui_density`** — *Arayüz Yoğunluğu ve Boşluk (UI Density & Spacing)* (`Cloud Sync v1`, varsayılan: `Comfortable (Default)`). Seçenekler: `Comfortable (Default)`, `Compact Spacing`. Kart iç boşluklarını, liste satır aralığını ve başlık nefes alanını metin boyutundan bağımsız olarak düzenler.
- **`general.surface_style`** — *Tuval Yüzey Stili (Canvas Surface Style)* (`Cloud Sync v1`, varsayılan: `Flat (Default)`). Seçenekler: `Flat (Default)`, `Subtle Paper Surface`. Düz (Flat) tam tema dolgusu kullanır; Subtle Paper Surface ise boşta işlemci tüketmeden hafif bir ton dokusu önbellekler.

## Sistem tepsisi, duyurular ve başlangıç davranışını yönetin

**Ayarlar → Genel** ekranının alt bölümü, GDP’nin Windows arka planında nasıl çalışmaya devam edeceğini ve **Ana Sayfa → Güncellemeler ve Gelen Kutusu** bildirimlerini yönetir:

- **`general.minimize_to_tray`** — *Pencere kapatıldığında sistem tepsisinde çalışmaya devam et* (`Cloud Sync v1`, varsayılan: `On`). Ana pencereyi kapattığınızda arayüz Windows bildirim alanına gizlenir; GDP Core, GDP Node ve onaylı arka plan görevleri kesintisiz devam eder.
- **`general.show_tray_icon`** — *Sistem tepsisi simgesini göster* (`Cloud Sync v1`, varsayılan: `On`). Windows bildirim alanında GDP simgesini gösterir. Simgeyi tepsi menüsünden gizlediyseniz geri getirmek için bu seçeneği tekrar açın.
- **`notifications.announcements_enabled`** — *Ürün duyurularını ve sürüm ipuçlarını göster* (`Cloud Sync v1`, varsayılan: `On`). Güncellemeler ve Gelen Kutusu’ndaki kritik olmayan ürün duyurularını denetler; kritik güvenlik uyarıları her zaman etkin kalır.
- **`general.startup_task`** — *Windows Oturum Başlangıcı Sahipliği* (`Local Security Policy · Pinned`, varsayılan: `Windows Managed`). Microsoft Store MSIX paketlerinde başlangıç izni kayıt defteri müdahalesi olmadan doğrudan **Windows Ayarları → Uygulamalar → Başlangıç** üzerinden yönetilir.

> Tema, yoğunluk ve sistem tepsisi değişiklikleri **Apply Changes** düğmesine bastığınız anda uygulanır; Genel ayarların hiçbiri GDP Core’u yeniden başlatmayı veya etkin MCP oturumlarını kesmeyi gerektirmez.

> **Yüzey:** `desktop` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-26
