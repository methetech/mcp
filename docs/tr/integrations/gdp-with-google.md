# GDP ile Google — Yapay Zekâ, Bulut, Web ve Ticaret

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google](../../en/integrations/gdp-with-google.md)  
> **MCP `doc_id`:** `gdp-with-google` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Gemini ve Antigravity’yi GDP’ye bağlayın. Google Cloud sanal makinelerini, Search Console, Google Analytics ve Merchant Center iş akışlarını inceleyin.

---

Gemini ve Antigravity’yi depolarınıza bağlayın. GDP ile Google Cloud kaynaklarını inceleyin, Search Console’da sitenizi denetleyin ve Merchant Center’daki ürün sorunlarını takip edin.

Gemini MCP / CLI ve GitHub’daki GDP Antigravity eklentisi

## Bağlantı Modları

- Antigravity GitHub eklentisi
- Gemini MCP / CLI Akışları
- Çoklu Ajan Sürekliliği

## İşinize uygun Google aracını seçin

### Bir depoda çalışın

İlgili dosyaları Gemini ile inceleyin. Değişiklikleri Antigravity ile onaylı depoda uygulayıp test edin.

### Altyapıyı veya bir siteyi inceleyin

Sanal makine durumuna Google Cloud’da, dizin durumuna Search Console’da, sayfa performansına PageSpeed Insights’ta bakın.

### Ürünleri veya işletme konumlarını inceleyin

Merchant Center’da reddedilen ürünleri, İşletme Profili’nde yanıt bekleyen yorumları bulun.

## Gemini ↔ Antigravity Köprüsü

Geniş kod tabanındaki çok dosyalı etkileşimleri Gemini ile izleyin, planı GDP checkpoint’inde sabitleyin ve uygulamayı Antigravity’de yerel doğrulamayla tamamlayın.

- **Gemini:** Geniş bağlam sentezi ve teşhis (`gdp-with-gemini`)
- **GDP Desktop ve Süreklilik:** `suggest_file_pack`, `checkpoint_context`, `external_agent`
- **Antigravity:** IDE/CLI uygulama ve doğrulama (`gdp-with-antigravity`)

## Ürün ve Araç Sayfaları

- **Google Cloud** (`gdp-with-google-cloud`): Çok projeli Google Cloud bağlantılarını keşfedin; Faturalandırma, etkin API’ler, ETag korumalı IAM, Compute Engine VM’leri, Cloud Run, Secret Manager üst verisi, OAuth markaları ve Apps Script projelerini inceleyin; gizli değerleri MCP’ye taşımadan cihaz üstü sır rotasyonu yapın. — https://mcp.methe.tech/gdp/ile/google/cloud
- **Search Console** (`gdp-with-google-search-console`): Google’ın bir URL hakkında ne bildirdiğini ve hangi standart adresi seçtiğini görün. Mülkünüzün tıklamalarını, gösterimlerini ve arama sorgularını karşılaştırın. — https://mcp.methe.tech/gdp/ile/google/search-console
- **Google Analytics** (`gdp-with-google-analytics`): Seçtiğiniz mülk ve dönem için GA4 raporlarını okuyun. Yayın veya ölçüm kontrolü sırasında son etkinliği gerçek zamanlı verilerle inceleyin. — https://mcp.methe.tech/gdp/ile/google/analytics
- **PageSpeed Insights** (`gdp-with-google-pagespeed-insights`): Herkese açık bir URL’yi Lighthouse ile ölçün ve mevcut gerçek kullanıcı verilerini CrUX üzerinden görün. Neyi düzelteceğinize karar vermeden önce veri kapsamını ve cihazı kontrol edin. — https://mcp.methe.tech/gdp/ile/google/pagespeed-insights
- **Tag Manager** (`gdp-with-google-tag-manager`): Tag Manager kapsayıcılarını, çalışma alanlarını, etiketleri, tetikleyicileri ve değişkenleri inceleyin. Kapsayıcı sürümünü yayımlamadan önce değişikliği tam olarak görün. — https://mcp.methe.tech/gdp/ile/google/tag-manager
- **Merchant Center** (`gdp-with-google-merchant-center`): Ürünlerin neden reddedildiğini inceleyin, uygun ürünleri veya raporları karşılaştırın ve katalog değişikliğini uygulamadan önce önizleyin. — https://mcp.methe.tech/gdp/ile/google/merchant-center
- **Business Profile** (`gdp-with-google-business-profile`): Doğru Google İşletme Profili konumunu seçin, yorumları ve yerel performansı inceleyin. Yorum yanıtlarını veya çalışma saatlerini güncellemeden önce gözden geçirin. — https://mcp.methe.tech/gdp/ile/google/business-profile
- **Gemini** (`gdp-with-gemini`): Gemini ve Gemini CLI’ı GDP dosya paketleri, kanıt kontrolleri, düğüm yönlendirmesi ve Antigravity/Codex devirleriyle eşleştirin. — https://mcp.methe.tech/gdp/ile/google/gemini
- **Antigravity** (`gdp-with-antigravity`): GDP eklentisini GitHub’dan kurun. Antigravity IDE/CLI oturumlarını koordine edin, görev bağlamını paylaşın ve yetkili cihazlarda çalışmayı doğrulayın. — https://mcp.methe.tech/gdp/ile/google/antigravity

> GDP, Me the Tech tarafından geliştirilen bağımsız bir üründür; Google ile bağlantılı değildir ve Google tarafından desteklenmez. Google, Gemini ve Antigravity ilgili sahiplerinin ticari markalarıdır.

## Sıkça Sorulan Sorular

GDP ile Gemini, Antigravity, Google Cloud, web ölçümü ve ticaret ürünlerini kullanma hakkında sık sorulan sorular.

### GDP üzerinden hangi Google ürünlerini kullanabilirim?

Google rehberleri Gemini, Antigravity, Google Cloud, Search Console, Google Analytics, PageSpeed Insights, Tag Manager, Merchant Center ve İşletme Profili’ni kapsar. Kaynak erişimi ilgili bağlantıya ve ürün izinlerine bağlıdır.

### Tek bir URL’nin arama, analiz ve performans verilerine birlikte bakabilir miyim?

Evet. PageSpeed ve CrUX için audit_url_full kullanın. Aynı incelemeye mevcut arama ve trafik verilerini eklemek için bağlı Search Console mülkünü ve GA4 mülk kimliğini verin.

### Google Cloud için hangi bağlantıyı kullanmalıyım?

Hedef proje için çevrimiçi GDP Node üzerindeki onaylı Google Cloud bağlantısını kullanın. Search Console, Analytics ve ticaret işlemlerinde ilgili Google ürünü için verilen yetki kullanılır.

### Gemini ve Antigravity bir GDP iş akışında birbirini nasıl tamamlar?

Gemini geniş bağlamlı depo analizi, çok dosyalı bağımlılık takibi ve günlük sentezinde öne çıkar; Antigravity ise çok adımlı araç kullanımıyla IDE ve CLI uygulamasında güçlüdür. GDP ikisini yapısal dosya paketleri, ortak checkpoint’ler ve yerel doğrulamayla birleştirir.

### Antigravity IDE veya CLI’ı GDP’ye nasıl bağlarım?

Halka açık GDP eklentisini agy plugin install https://github.com/methetech/gdp-agy ile kurup tarayıcıda OAuth (PKCE) yetkilendirmesini tamamlayın. Elle MCP kurulumu için https://mcp.methe.tech/gdp/mcp kullanılır. Hesaba bağlı süreklilik çevrimiçi cihaz olmadan çalışabilir; yerel depo işlemleri için yetkili çevrimiçi GDP Desktop veya GDP Node ve yerel politika izni gerekir.

### GDP, Antigravity’nin doğal dosya ve terminal araçlarının yerini mi alır?

Hayır. Doğrulanmış yerel çalışma alanında Antigravity hızlı doğal editör ve terminal araçlarını kullanmaya devam eder; GDP ise süreklilik checkpoint’leri, Agora çalışma alanı koordinasyonu, kanıt doğrulaması, çoklu düğüm yönlendirmesi ve kontrollü Git yayını için ortak kontrol düzlemi olur.

### GDP, external_agent üzerinden yerel Antigravity veya Gemini CLI oturumlarını koordine edebilir mi?

Evet. GDP Desktop kurulu ve uygun durumdaki Antigravity ve Gemini CLI çalışma zamanlarını yerel izin modunuz, kesin oturum kimlikleri, olay imleçleri ve Acil Durdurma sınırlarıyla yönetebilir.

### GDP, Gemini’nin büyük kod depolarını temizce okumasını nasıl sağlar?

suggest_file_pack, search_repo ve read_files gibi araçlar, eski manuel yüklemeler yerine onaylı makinenizden güncel ve hedefli depo dilimlerini doğrudan toplar.

### Antigravity’de başlattığım bir projeden bir parçayı Codex veya Claude Code’a devredebilir miyim?

Evet. Doğrulanmış ilerlemeyi ve kesin dosya kapsamını checkpoint_context ile kaydedip çalışma alanı kapsamlarını kontrol ederek Codex veya Claude Code’un aynı GDP şeridinden temizce devam etmesini sağlayabilirsiniz.

### Antigravity, GDP üzerinden başka bir Windows bilgisayarı yönetebilir mi?

Evet. Çoklu düğüm yönlendirmesiyle (list_gdp_nodes, select_gdp_node, get_selected_gdp_node) özel IP tanımlamadan veya SSH portu açmadan hesabınıza bağlı Windows, macOS ya da Linux üzerindeki başka bir çevrimiçi yetkili GDP Desktop veya GDP Node’u hedefleyebilirsiniz. Sunulan işlemler hedef yeteneğe ve yerel politikaya bağlıdır.

### GDP, Google AI veya Gemini kotalarımı yeniden satar mı?

Hayır. Google, Gemini ve Antigravity planlarınız sıfır token komisyonuyla GDP’den tamamen ayrı kalır.

### Paralel Antigravity ajanları çalışırken commitlenmemiş değişiklikler nasıl korunur?

GDP’nin çalışma alanı koordinasyonu, Agora kroniği ve Patch Doctor ön-görüntü kontrolleri aktif kapsamları görünür kılar ve paralel yerel emeğin sessizce ezilmesini engeller.

### macOS veya Linux’taki Antigravity’den GDP’ye bağlanabilir miyim?

Evet. Halka açık eklentiyi kurun veya https://mcp.methe.tech/gdp/mcp üzerinden bağlanın. Yetkili çevrimiçi hedefler Windows GDP Desktop (Windows 10 build 19041+ veya Windows 11), macOS GDP Node (Apple Silicon, macOS 13+) ve Linux GDP Node (x86_64) olabilir. macOS ve Linux’ta GDP Node ve gdp CLI görsel inceleme için GDP Web ile birlikte çalışır. İşlem öncesi çalışma zamanı yeteneğini ve yerel politikayı doğrulayın.
