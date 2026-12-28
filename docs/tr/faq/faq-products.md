# SSS: Ürünler, GDP ve MCP

> **Canlı Kanonik Sayfa:** https://methe.tech/sss/#products  
> **İngilizce Sürüm:** [https://methe.tech/faq/#products](../../en/faq/faq-products.md)  
> **MCP `doc_id`:** `faq-products` · **Koleksiyon:** `faq` · **Güncelleme:** 2026-12-28

11 yanıtlanmış soru: Ürünler, GDP ve MCP.

---

## Git Diff Patcher (GDP) nedir?

Git Diff Patcher (GDP), Me the Tech'in yapay zeka destekli yerel yürütme sistemidir. Desteklenen yapay zeka istemcilerini kendi makinenizdeki kod depolarına, araçlara, terminale ve iş akışlarına GDP Desktop üzerinden bağlar. Neye erişilebileceğini, hangi işlemlerin otomatik çalışacağını ve hangi yama ya da komutların açık onay gerektireceğini sizin yerel politikanız belirler.

## mcp.methe.tech MCP Geçidi nasıl çalışır; makineme doğrudan erişir mi?

Bir yapay zeka istemcisini https://mcp.methe.tech/gdp/mcp uç noktasına bağlamak makineniz üzerinde doğrudan yetki vermez. Barındırılan MCP Geçidi OAuth kimlik doğrulaması, oturum yönlendirme ve aktarım katmanını yönetir; gerçek depo okuma, yama uygulama, kontrol ve araç çalıştırma işlemleri ise yerel politikanız ve onay kurallarınız altında GDP Desktop içinde kalır.

## GDP nasıl fiyatlandırılır ve GDP Cloud planları neleri kapsar?

Yerel işleri GDP Desktop kendi makinenizde yürütür; Free katmanı ise tek bir aktif oturum için paylaşımlı Gateway bağlantısı sunar. Ücretli GDP Cloud planları (Lite, Plus, Pro ve Enterprise) yönetilen mcp.methe.tech Gateway kapasitesini, eşzamanlı bağlı oturum sayısını, senkronizasyonu ve kuyruk önceliğini belirler; yapay zeka model aboneliğinizi içermez veya yeniden satmaz.

## Ekobol nedir?

Ekobol, Me the Tech'in AR-GE aşamasındaki çoklu pazaryeri ticaret altyapısıdır. Stok senkronizasyonu, yapay zeka destekli katalog ve fiyatlandırma, birleşik sipariş akışı ve marj görünürlüğü geliştirme hedefleridir; yayınlanmış ürün, hazır pazaryeri bağlantısı veya canlı performans taahhüdü değildir. Ticaret hizmetleri ayrıca kapsamlandırılır.

## Akademik Makale ve Medya Analiz Platformu nedir?

Akademik yayınlar ve medya kaynaklarındaki iddiaları izlemek için geliştirilen bir AR-GE kanıt analizi platformudur. Sadece kaynak listelemekle kalmaz; atıf zincirlerini haritalar, kaynak izlenebilirliğini görünür tutar ve kanıtların nerede uyuşup nerede çeliştiğini ortaya koyar.

## GDP kod düzenlemenin dışında ne yapabiliyor?

Yetkili GDP rotalarında depo bağlamını toplu okuyabilir, yerel kontrolleri ve kanıt kayıtlarını inceleyebilir, görselleri karşılaştırabilir, bağlı yerel uygulamalar ve kapsamlandırılmış bulut servisleriyle çalışabilirsiniz. Örneğin [Google Cloud Compute Engine](https://methe.tech/yardim/gdp/google-cloud-compute-inceleme-ve-yonetim/) ve [görsel inceleme](https://methe.tech/yardim/gdp/gorselleri-ve-yerel-onizleme-sayfalarini-inceleme/) rehberleri vardır. Her aracın etkin sözleşmesi, yetkisi ve onayı ayrıca kontrol edilmelidir.

## GDP’de bir işlem sonucunu nasıl doğrularım?

Bir aracın katalogda görünmesi, isteğin kuyruğa alınması veya ön kontrolden geçmesi başarılı yürütme kanıtı değildir. Kesin işlem kaydı, yerel kontrol sonucu ve beklenen gerçek durumla doğrulayın. [Kanıt doğrulama](https://methe.tech/yardim/gdp/gdp-islem-ve-yama-iddialarini-dogrulama/) ve [belirsiz sonuçlardan kurtarma](https://methe.tech/yardim/gdp/belirsiz-gdp-islemlerini-kurtarma/) rehberlerine bakın. Sonucu belirsiz değişiklikleri otomatik tekrar etmeyin.

## Akademik pilot başvurusundan sonra ne olur?

Başvuru değerlendirme için kaydedilir ve yeni bir e-posta için bekleyen hesap oluşturabilir. Takvim ve erişim ayrı bildirilir; alınan talep genel yayın veya hassas içerik yükleme izni değildir. [Rehberi okuyun](https://methe.tech/yardim/gdp/akademik-analiz-pilot-basvurusu/).

## Me the Tech Feed nedir ve AI araç yetkisi verir mi?

Feed kamusal MIT lisanslı taşınabilir artifact kataloğudur. Kullanımdan önce doğal kaynağı, lisansı, uyumluluğu, beyan edilen etkileri ve doğrulamayı inceleyin. L1/L2 kontrolleri canlı model performansı kanıtı değildir; Feed araç yetkisi vermez. [Rehberi okuyun](https://methe.tech/yardim/gdp/feed-artifactlarini-kesfetme-ve-kullanma/).

## Hangi ürünler yayınlanmış, AR-GE aşamasında veya kaynak olarak açık?

GDP yayınlanmış yerel öncelikli yürütme ve yama inceleme sistemidir; Feed https://feed.methe.tech/ adresindeki yayınlanmış, sürümlü yeniden kullanılabilir ajan varlıkları kütüphanesidir. Ekobol ve akademik/medya analiz platformu AR-GE girişimleridir, genel kullanıma açık üretim ürünleri değildir; akademik pilot başvurusu erişim onayı değildir. Kaynak dizini SRM istemi ve açık GDP Antigravity eklentisi gibi yayınlanmış varlıkları içerir; yayınlanma sağlayıcının resmî onayı anlamına gelmez.

## GDP Antigravity eklentisi açık kaynak mı?

Evet. github.com/methetech/gdp-agy adresindeki bağımsız eklenti paketi ve altı iş akışı becerisi MIT lisanslıdır. Barındırılan GDP hizmeti ayrı ve tescillidir. Eklenti OAuth yürütme MCP kullanır; Google onayı ima etmez. Diğer yayımlanmış kaynakların kendi lisans koşulları vardır.
