# SSS: Mühendislik Hizmet Alanları ve Ticaret Çözümleri

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/  
> **İngilizce Sürüm:** [https://methe.tech/services/](../../en/faq/faq-services-domains.md)  
> **MCP `doc_id`:** `faq-services-domains` · **Koleksiyon:** `faq` · **Güncelleme:** 2026-12-26

46 adet sayfa bazlı yanıtlanmış soru (7 kaynak bölüm).

---

## Genel Hizmetler

Me the Tech kapsamlandırma yaklaşımı, klasik danışmanlıklardan farkı, proje süreleri ve teslim sahipliği.

### Problemime hangi hizmetin uyduğundan emin değilsem nereden başlamalıyım?

Yapay Zeka ve Otonom Sistemlere Hazırlık çalışmasıyla (/hizmetler/buradan-baslayin) başlayabilirsiniz. Önce iş darboğazlarını haritalıyor, kural tabanlı yazılımın çözebileceği yerleri yapay zeka gerektiren adımlardan ayırıyor ve somut bir pilot yol haritası çıkarıyoruz.

### Me the Tech klasik yapay zeka danışmanlıklarından veya serbest çalışan pazarlarından nasıl ayrılır?

Klasik danışmanlıklar sunum aşamasında kalır, dağınık serbest teslimler ise kırılgan prototipler üretir. Me the Tech kendi canlı yapay zeka altyapısını (GDP dahil) işleten bir mühendislik ekibi olarak sürümlü kod, değerlendirme testi ve güvenlik sınırlarıyla canlı sistem teslim eder.

### Bir projede kural tabanlı yazılım ile yapay zeka arasındaki sınırı nasıl çiziyorsunuz?

Kuralların, hesaplamaların veya API akışlarının öngörülebilir olduğu her yerde deterministik yazılım kullanıyoruz. Olasılıksal yapay zeka modellerini yalnızca yapılandırılmamış veri veya muhakeme gereken adımlarda şema ve onay korumalarıyla devreye alıyoruz.

### Mevcut ERP, CRM, veritabanı ve bulut altyapımızla entegre çalışabilir misiniz?

Evet. Çoğu çalışmada mevcut sistemlerinize tip-güvenli API, webhook, MCP sunucusu veya kontrollü işçi sınırlarıyla bağlanıyoruz; Google Cloud, Cloudflare, AWS, Azure veya kurum içi sunucularla uyumlu mimariler kuruyoruz.

### Keşiften canlıya geçişe kadar tipik bir proje süresi nasıldır?

Hazırlık değerlendirmesi genellikle 1 ila 2 hafta, odaklı bir pilot veya entegrasyon 2 ila 6 hafta sürer; çok katmanlı platform modernizasyonları ise her aşamada doğrulanabilir çıktı veren 2 haftalık teslim dilimleriyle ilerler.

### Proje bittiğinde kaynak kodu ve altyapı sahipliği tamamen bize mi geçer?

Evet. Projeniz için geliştirilen özel yazılım, promptlar, değerlendirme testleri, MCP sunucuları ve yayın betikleri tedarikçi kilidi olmadan tamamen kendi kod depolarınızda teslim edilir.

### Danışmanlık ve geliştirme projelerinde fiyatlandırma nasıl yapılır?

Teknik fizibiliteyi netleştiren ilk 60 dakikalık keşif görüşmesi ücretsizdir. Danışmanlık saatlik, geliştirme projeleri ise teslim kriterleri önceden yazılı olarak belirlenen aşamalı kapsamlar üzerinden fiyatlandırılır.

### Canlıya geçiş sonrasında bakım ve güvenilirlik desteği veriyor musunuz?

Evet. Her proje canlıya geçiş sonrası hata düzeltme ve devir desteği içerir; canlı yapay zeka sistemleri çalıştıran ekipler değerlendirme testleri ve model güncellemeleri için Yönetilen Ajan Operasyonları ile devam edebilir.

## Ürün ve Yazılım Mühendisliği

Ürün ve Yazılım Mühendisliği hizmet seçimi, Astro/kenar web mimarisi tercihleri ve yapay zeka hız dengesi.

### Ürün ve Yazılım Mühendisliği altındaki dört hizmetten hangisini seçmeliyim?

Mevcut ürününüze canlı yapay zeka özellikleri bağlamak için Uygulamalı Yapay Zeka Sistemleri, yazılım ekibinizin üretim hattını güçlendirmek için Otonom Yazılım Mühendisliği, hızlı web platformu için AI-Native Web Uygulamaları, insan-yapay zeka arayüz tasarımı için AI-Native Ürün ve Etkileşim Mühendisliğini seçebilirsiniz.

### Ürün ve Yazılım Mühendisliği ile Otonom Sistemler arasındaki fark nedir?

Ürün ve Yazılım Mühendisliği kullanıcıya dokunan uygulamalara, web platformlarına, etkileşimli arayüzlere ve yazılım teslim hatlarına odaklanır. Otonom Sistemler ise çok adımlı arka plan orkestrasyonu ve operasyonel ajan iş akışlarını kapsar.

### Me the Tech neden ağır SPA mimarileri yerine sıkça statik-öncelikli Astro ve kenar mimarisini tercih eder?

Ağır istemci JavaScript uygulamaları mobil hızı ve SEO taramasını zorlaştırır. Statik-öncelikli Astro ile Cloudflare Workers API katmanını birleştirmek anında HTML yanıtı, yüksek Core Web Vitals skorları ve yalnızca gereken yerlerde çalışan hafif etkileşim sağlar.

### Ürün içi yapay zeka özelliklerinin hızlı, kararlı ve düşük maliyetli kalmasını nasıl sağlıyorsunuz?

Çekirdek iş mantığını deterministik tutuyor, model çağrılarını tip-güvenli şemalar ve akışlı veya asenkron kuyruklar arkasına alıyor, gecikme ile token limitleri tanımlıyor ve model yavaşladığında sistemi kilitlemeyen geri dönüş yolları kuruyoruz.

### Mevcut bir React, Node veya eski web uygulamasını sıfırdan yazmadan kademeli iyileştirebilir misiniz?

Evet. Canlı trafiği durdurmadan kenar önbellekleme, temiz API kontratları, yapay zeka özellikleri ve hızlı yeni rotaları mevcut uygulamanıza adım adım entegre edebiliyoruz.

### Geliştirmelerde ağırlıklı olarak hangi teknoloji yığınını kullanıyorsunuz?

İş yüküne göre TypeScript, Astro, React, Node.js, Cloudflare Workers/Pages, PostgreSQL, Cloudflare D1 ve uzun vadede bakımı kolay REST veya MCP API kontratlarıyla çalışıyoruz.

## Otonom Sistemler

Otonom Sistemler hizmet seçimi, Zapier/n8n karşılaştırması ve canlı ortam güvenlik sınırları.

### Otonom Sistemler altındaki dört hizmetten hangisini seçmeliyim?

Çoklu ajan koordinasyonu için Ajan Orkestrasyonu, API ve belge akışlarını birleştirmek için Akıllı İş Akışı Otomasyonu, ekip onay ve sorumluluk düzeni için İnsan-Ajan İşletim Modeli, API sunmayan ekranlar için ise Tarayıcı ve Eski Sistem Otomasyonunu seçebilirsiniz.

### Özel Otonom Sistemler Mühendisliği Zapier, Make veya n8n gibi araçlardan nasıl ayrılır?

Zapier, Make ve n8n hızlı hafif bağlantılar için uygundur; ancak dallanan iş mantığı, sıkı yetki sınırları, Git sürüm kontrolü, otomatik test ve hata kurtarma gerektiğinde görsel akışlar hızla kırılganlaşır. Özel mühendislik akışları kod tabanlı, testli ve tam izlenebilir çalışır.

### Bir iş akışında ne zaman normal kod yerine yapay zeka ajanı kullanılmalı?

Girdiler ve kurallar sabit olduğunda klasik deterministik kod her zaman daha hızlı ve ucuzdur. Ajan yaklaşımını yalnızca yapılandırılmamış veri yorumlama, dinamik araç seçimi veya istisna sınıflandırması gereken adımlarda kullanıyoruz.

### Otonom sistemler tamamen insan onayı olmadan mı çalışır?

Kesinlikle kör biçimde değil. Canlı ajan sistemleri kademeli yetki uygular: düşük riskli okuma ve taslak adımları otomatik ilerlerken finansal, müşteriye dönük veya kritik yazma adımları denetim kayıtlı insan onayında durur.

### API desteği olmayan eski yazılımlar veya tedarikçi portalları otomatize edilebilir mi?

Evet. Tarayıcı ve Eski Sistem Otomasyonu kapsamında izole tarayıcı yürütmesi, yapısal ekran doğrulaması ve 2FA veya son onay duraklamalarıyla güvenlik kurallarını ihlal etmeden otomasyon kuruyoruz.

### Çoklu ajan akışlarının sonsuz döngüye girmesini veya token yakmasını nasıl önlüyorsunuz?

Sert adım ve token bütçeleri, açık durum makineleri, tekrar-güvenli araç çağrıları, yapılandırılmış hata kuyrukları ve bağımsız doğrulama kontrolleriyle takılan işlemleri erken yakalayıp güvenli biçimde yükseltiyoruz.

## Bilgi ve Veri Sistemleri

Bağlam Mühendisliği, RAG ve fine-tuning ayrımı, yetki güvenli erişim ve veri analitiği mimarisi.

### Bağlam Mühendisliği, Bilgi Erişimi (RAG) ve ince ayar (fine-tuning) arasında nasıl seçim yapmalıyım?

Çalışma zamanı talimatları, araç şemaları ve operasyon durumu için Bağlam Mühendisliği; sık değişen güncel belgelerden kaynaklı bilgi çekmek için RAG kullanılır. Fine-tuning ise yalnızca bağlam ve erişim temizlendikten sonra özel biçim veya dar sınıflandırma gerekiyorsa tercih edilir.

### Bilgi ve Veri Sistemleri altındaki dört hizmetten hangisini seçmeliyim?

Prompt/bellek montaj mimarisi için Bağlam Mühendisliği, kurumsal hibrit arama ve RAG için Bilgi ve Erişim Sistemleri, PDF/fatura/sözleşme çıkarımı için Doküman ve Dil Zekâsı, birleşik KPI ve analitik için Veri ve Karar Zekâsı uygundur.

### Milyon token bağlam pencereleri varken Bağlam Mühendisliği hâlâ neden gerekli?

Dev ham belgeleri tek seferde modele yığmak gecikmeyi ve maliyeti fırlatır, dikkat kalitesini düşürür. Sürümlü, önbellek dostu ve yalnızca yetkili veriyi taşıyan bağlam hatları çok daha düşük maliyetle daha yüksek doğruluk üretir.

### RAG kurulumu yapay zeka halüsinasyonlarını tamamen sıfırlar mı?

Hiçbir erişim mimarisi tek başına sıfır olasılıksal hata garantisi vermez. Ancak hibrit arama, kaynak atfı, yetki filtreleme ve şema doğrulaması birlikte kullanıldığında doğruluğu ciddi biçimde yükseltir ve dayanaksız ifadeleri görünür kılar.

### Erişim sistemleri mevcut kullanıcı, departman veya müşteri yetki sınırlarımızı korur mu?

Evet. Rol ve kiracı yetkileri belge meta verisiyle birlikte dizinlenir ve parçalar modele ulaşmadan önce doğrudan sorgu katmanında uygulanır; asla sadece prompt ricasına bırakılmaz.

### Doküman ve erişim hatları Türkçe ve İngilizce iş belgelerini sorunsuz işler mi?

Evet. Parçalama, hibrit arama ve yapısal veri çıkarımını Türkçe ek yapısı, iki dilli teknik kılavuzlar, faturalar, sözleşmeler ve ürün katalogları üzerinde doğrudan doğrulayarak kuruyoruz.

## Altyapı ve Entegrasyon

Altyapı ve Entegrasyon hizmet seçimi, MCP ve özel API farkı, bulut ile egemen yapay zeka barındırma kararları.

### Altyapı ve Entegrasyon altındaki dört hizmetten hangisini seçmeliyim?

Korumalı alan ve dayanıklı iş yürütme için Ajan Çalıştırma Altyapısı, istemcileri sistemlerinize bağlamak için MCP, Araç ve API Entegrasyonu, izole veya kendi sunucunuzda model çalıştırmak için Özel/Hibrit/Egemen Yapay Zeka, kenar bilişim ve web kararlılığı için Uygulama ve Web Altyapısını seçebilirsiniz.

### Her yapay zeka istemcisi için ayrı API kodu yazmak yerine neden MCP sunucusu kurmalıyız?

Model Context Protocol (MCP); ChatGPT, Claude ve IDE ajanları genelinde araç şemalarını, OAuth güvenliğini ve keşfi tek standartta toplar. Tek bir tip-güvenli MCP sınırını yönetmek yeni istemciler çıktığında kırılgan bağlantı kodunu ortadan kaldırır.

### Yönetilen bulut yapay zeka API servisleri ile özel/açık ağırlıklı barındırma arasında nasıl karar verilir?

Hız ve en üst muhakeme kalitesi öncelikliyse bölgesel kurumsal bulut API uç noktaları (Vertex AI vb.) uygundur. Katı veri yerleşimi, izole ağ güvenliği veya yüksek hacimde sabit maliyet gerektiğinde özel VPC veya adanmış GPU üzerinde açık ağırlıklı model barındırma tercih edilir.

### Ajan Çalıştırma Altyapısı pratikte hangi bileşenleri yönetir?

Ajanlar gerçek araçları çağırırken kuyruklama, kilit (lease), korumalı alan (sandbox), yetki kapsamı, tekrar deneme, zaman aşımı ve yapılandırılmış kanıt günlüklerini yöneten çalışma zamanı katmanıdır.

### Yapay zeka içermeyen standart web ve kenar altyapı projeleri de üstleniyor musunuz?

Evet. Uygulama ve Web Altyapısı kapsamında Cloudflare Workers/Pages, API geçitleri, PostgreSQL/D1 mimarisi, önbellekleme, güvenlik başlıkları ve tekrarlanabilir yayın hatları kuruyoruz.

### Bağlı entegrasyonlarda API anahtarları ve yetki bilgileri nasıl korunur?

Ortak yönetici anahtarları yerine en az yetkili kapsamlı tokenlar, kullanıcı bazlı OAuth, kod deposu dışında gizli anahtar yönetimi, alan adı izin listeleri ve denetlenebilir işlem günlükleri uygulanır.

## Yapay Zeka Operasyonları ve Kontrol

Yapay Zeka Operasyonları ve Kontrol altındaki altı hizmetin seçimi, mevcut sistemleri sertleştirme ve maliyet dengesi.

### Yapay Zeka Operasyonları ve Kontrol altındaki altı hizmetten hangisini seçmeliyim?

Merkezi görünürlük ve acil durdurma için AgentOps Kontrol Düzlemi, otomatik testler için Güvenilirlik ve Değerlendirme, onay kapıları ve güvenlik için Yetki ve Çalıştırma Kontrolleri, denetim kayıtları için Teknik Yönetişim, maliyet optimizasyonu için AI FinOps, sürekli bakım için Yönetilen Ajan Operasyonlarını seçebilirsiniz.

### Demoda kusursuz görünen yapay zeka sistemleri canlıda neden sıkça bozulur?

Demolar sağlayıcı model güncellemelerini, kirli gerçek verileri, gecikme sıçramalarını, döngüye giren tekrarları ve araç yan etkilerini test etmez. Operasyon ve kontrol katmanı canlı sistemlerin etrafına değerlendirme, telemetri, bütçe tavanı ve yetki sınırları kurar.

### Halihazırda kendi ekibimizin kurduğu canlı bir yapay zeka sistemine bu kontrolleri sonradan ekleyebilir misiniz?

Evet. Çoğu çalışma, mevcut bir sistemde yükselen API faturaları, sessiz kalite düşüşü veya güvenlik incelemesi engeli ortaya çıktıktan sonra başlar; sistemi sıfırdan yazmadan gözlemlenebilir ve kontrollü hale getiriyoruz.

### Bir prompt veya model değişikliğinin sistemi gerçekten iyileştirdiğini nasıl kanıtlıyorsunuz?

Gerçek iş verilerinden oluşturulmuş referans setleri üzerinde doğruluk, şema uyumu, gecikme ve işlem başı maliyeti her yayından önce otomatik kıyaslayan regresyon paketleri kuruyoruz.

### AI FinOps ve model yönlendirme kaliteyi düşürmeden API maliyetini nasıl azaltır?

Tasarruf iş yüküne göre değişmekle birlikte; önbellekleme, bağlam sadeleştirme ve basit sınıflandırma/biçimlendirme işlerini pahalı üst modeller yerine hızlı ekonomik modellere yönlendirme değerlendirme testleri eşliğinde ciddi maliyet düşüşü sağlar.

### Teknik yönetişim çalışması KVKK, GDPR veya EU AI Act için hukuki danışmanlığın yerini alır mı?

Hayır. Biz denetim için gereken doğrulanabilir teknik kanıt katmanını (karar izi, sürüm geçmişi, onay kayıtları ve erişim kontrolleri) kurarız; hukuki sınıflandırma yetkili hukuk danışmanlarıyla yürütülmelidir.

## Ticaret Sistemleri

Me the Tech Ticaret Çözümleri, Shopify/ikas/WooCommerce karşılaştırması, iyzico/Trendyol entegrasyonları ve Ekobol ilişkisi.

### Me the Tech Ticaret Çözümleri klasik bir hazır şablon e-ticaret ajansından nasıl ayrılır?

Hazır şablon ajansları mağaza temasının üzerine birbiriyle çakışan eklentiler yığar. Me the Tech katalog verisi, stok mutabakatı, ödeme güvenilirliği, pazaryeri API bağlantıları, teknik SEO ve geçiş süreçlerini tek veri sözleşmesiyle mühendislik düzeyinde kurar.

### Özel Ticaret Mühendisliği; Shopify, ikas, Ticimax veya WooCommerce altyapılarıyla nasıl kıyaslanır?

Shopify, ikas, Ticimax ve WooCommerce standart mağazalar için iyi başlangıçlardır. Özel Ticaret Mühendisliği; eklentiler mobil hızı düşürdüğünde, çoklu pazaryeri stoğu şaştığında, özel ödeme/B2B kuralları kilitlendiğinde veya geçici yamalar temiz mimariden pahalı hale geldiğinde gerçek fark yaratır.

### Tüm mağazayı yeniden kurmadan yalnızca ödeme veya pazaryeri senkronu gibi tek bir sorunu çözebilir miyiz?

Evet. Altı ticaret hizmetinin her biri en yüksek sürtünme yaratan tek katmana odaklı olarak bağımsız alınabilir; sorun birden fazla katmana yayılıyorsa aşamalı bir modernizasyon planı kurulur.

### Hangi pazaryerleri, ERP sistemleri ve ödeme geçitleriyle entegrasyon kuruyorsunuz?

Trendyol, Hepsiburada, Google/Meta ürün beslemeleri, ERP/muhasebe sistemleri (Logo, Paraşüt veya özel SQL/API uçları) ile iyzico, PayTR ve Stripe gibi ödeme geçitlerine tekrar-güvenli (idempotent) webhook ve kuyruk mimarisiyle entegrasyon kuruyoruz.

### E-ticaret platform geçişinde organik SEO trafiğini ve canlı siparişleri nasıl koruyorsunuz?

Canlıya dokunmadan önce tüm eski URL envanterini donduruyor, birebir kalıcı 301 yönlendirme haritasını otomatik test ediyor, hazırlık ortamında Product/Offer yapısal verisi ile Core Web Vitals ölçümlerini doğrulayıp geri alınabilir aşamalarla geçiş yapıyoruz.

### İndirim ve kampanya dönemlerindeki ani trafik artışlarında mağaza hızını nasıl koruyorsunuz?

Kenar önbellekli katalog ve ürün sayfalarını izole ödeme ve atomik stok rezervasyon API katmanından ayırarak kampanya yoğunluğunun mağazayı yavaşlatmasını veya aşırı satış yaratmasını önlüyoruz.

### Ekobol ile Me the Tech Ticaret Çözümleri arasında nasıl bir ilişki vardır?

Ekobol, otonom çoklu pazaryeri operasyonları için geliştirdiğimiz kendi Ar-Ge ürünümüzdür. Ekobol tarafında kanıtlanan stok mutabakatı, net marj ve katalog otomasyonu desenleri bugün özel Ticaret Çözümleri projelerimize doğrudan yansır.

### E-ticaret kataloglarını Google yanında yapay zeka arama motorları (GEO) için de optimize ediyor musunuz?

Evet. Temiz sunucu/statik HTML, doğru Product/Offer/Breadcrumb/FAQ yapısal verisi, varyantlarda disiplinli kanonik kuralları ve düşük TTFB ile kataloğunuz hem Google hem yapay zeka alışveriş asistanları tarafından net okunur.
