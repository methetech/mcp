# SSS: Ürün Portföyü, Ekobol ve Akademik Analiz Platformu

> **Canlı Kanonik Sayfa:** https://methe.tech/urunler/  
> **İngilizce Sürüm:** [https://methe.tech/products/](../../en/faq/faq-products-portfolio.md)  
> **MCP `doc_id`:** `faq-products-portfolio` · **Koleksiyon:** `faq` · **Güncelleme:** 2026-12-26

21 adet sayfa bazlı yanıtlanmış soru (3 kaynak bölüm).

---

## Genel Ürün Portföyü

Me the Tech yazılım ürünleri, yayın durumları, yerel-öncelikli mimari ve kurumsal kurulum seçenekleri hakkında yanıtlar.

### Hangi Me the Tech ürünleri bugün aktif, hangileri Ar-Ge veya pilot aşamasında?

Git Diff Patcher (GDP), GDP Desktop yerel çalıştırma ortamı ve mcp.methe.tech barındırılan OAuth MCP bağlantısıyla bugün aktiftir. Ekobol çoklu pazaryeri ticaret altyapısı olarak Ar-Ge aşamasında ilerler; Akademik Makale ve Medya Analiz Platformu ise pilot kullanım başvurularına açıktır.

### Me the Tech ürünleri ile özel mühendislik hizmetleri arasındaki fark nedir?

Me the Tech ürünleri yerel yapay zeka yürütme kontrolü, çok kanallı ticaret senkronizasyonu ve kanıta dayalı literatür analizi gibi tekrarlayan operasyonel sorunlar için geliştirilen yeniden kullanılabilir yazılımlardır. Özel hizmetler ise kurumunuzun kendi altyapısına ve iş kurallarına özgü mimari sorunları çözer.

### Me the Tech ürünleri beni tek bir yapay zeka model sağlayıcısına kilitler mi?

Hayır. Git Diff Patcher (GDP) gibi Me the Tech ürünleri halihazırda kullandığınız ChatGPT ve Claude gibi desteklenen istemcilerle çalışır; model token erişimini yeniden satmaz ve kapalı sağlayıcı kilidi oluşturmaz.

### Me the Tech yerel-öncelikli ürün tasarımı yalnızca bulutta çalışan SaaS araçlarından nasıl ayrılır?

GDP yerel-önceliklidir: uygun depo işlemleri GDP Desktop’ta yerel çalışma alanı ve onay kuralları altında yürütülür. Bağlı işlerde seçili dosyalar, diff’ler, sonuçlar ve çalışma alanı bilgileri Gateway üzerinden bağlı istemciye aktarılabilir; hesaba bağlı devamlılık ve kullanım kayıtları ayrı saklanabilir. Hassas içerik paylaşmadan önce GDP veri akışı kılavuzunu inceleyin. Diğer ürünlerin kendi veri akışları vardır.

### Me the Tech ürünleri neden MCP ve XML gibi açık standartlar üzerine kurulur?

Model Context Protocol (MCP) ve yapılandırılmış XML şemaları iş akışlarınızın farklı yapay zeka istemcileri ve modelleri arasında taşınabilir kalmasını sağlar. Tek bir tedarikçiye bağlı kırılgan eklentiler yerine denetlenebilir sözleşmeler elde edersiniz.

### Bir Me the Tech ürünü kurumumuz için özel veya kendi altyapımızda kurulabilir mi?

Evet. Kendi altyapısında barındırma, özel onay politikaları, denetim saklama kuralları veya mevcut sistemlerle özel entegrasyon isteyen ekipler Me the Tech iletişim sayfasından kurumsal kapsam talep edebilir.

### Taahhüt vermeden önce bir Me the Tech ürününü nasıl deneyebilirim?

Git Diff Patcher (GDP) kullanımına hemen Ücretsiz ($0/ay) katmanla başlayabilir, Akademik Analiz Platformu sayfasından pilot başvurusu gönderebilir veya Ekobol için iletişim sayfasından teknik brifing isteyebilirsiniz.

## Ekobol

Ekobol, klasik pazaryeri entegratörlerinden farkı, kanal kapsamı, net marj hesabı ve güncel Ar-Ge durumu.

### Ekobol hangi operasyonel problemi çözmek için geliştiriliyor?

Ekobol, küçük ve orta ölçekli satıcıların büyük bir operasyon ekibi kurmadan birden fazla pazaryerinde düzenli satış yapabilmesi için tasarlanıyor. Çoklu pazaryeri stok senkronu, katalog varyantları, marj odaklı fiyatlandırma ve birleşik sipariş akışını tek çalışma düzeninde toplar.

### Ekobol, Entegra, Dopigo veya Propars gibi klasik pazaryeri entegratörlerinden nasıl ayrılıyor?

Klasik entegratörler ağırlıklı olarak temel ürün aktarımı ve sipariş çekmeye odaklanır; katalog temizliği, kanal bazlı net kârlılık ve istisna yönetimi çoğunlukla manuel kalır. Ekobol stok mutabakatını, yapay zeka destekli katalog yönetimini ve komisyon sonrası gerçek marj takibini tek otomasyon merkezinde birleştirir.

### Ekobol birden fazla satış kanalında aşırı satışı (overselling) nasıl engelliyor?

Ekobol bağlı tüm pazaryerleri ve mağazalar arasında merkezi stok mutabakatı kurar. Bir kanalda sipariş, iptal veya iade gerçekleştiğinde stok bakiyesi diğer tüm kanallara otomatik kurallarla yansıtılır.

### Ekobol hangi pazaryerleri ve satış kanallarına göre tasarlanıyor?

Ekobol mimarisi Trendyol ve Hepsiburada gibi büyük yerel pazaryerlerinin yanı sıra kendi e-ticaret mağazanız ve birleşik kargo/sipariş akışlarını tek merkezden yönetmeye odaklanır.

### Ekobol anlık net ürün kârlılığını nasıl hesaplar?

Ekobol her satış kanalının kendi komisyon oranlarını, kargo/lojistik maliyetlerini ve iade oranlarını SKU fiyatıyla birlikte modelleyerek yanıltıcı brüt ciro yerine net birim kârlılığı görünür kılar.

### Ekobol şu anda self-servis SaaS olarak herkese açık mı?

Ekobol şu anda aktif bir Ar-Ge girişimidir. Bugün canlı ortamda çoklu pazaryeri entegrasyonu, stok senkronizasyonu veya sipariş otomasyonu gerekiyorsa Me the Tech Ticaret Çözümleri üzerinden özel mimari kurulumu sağlıyoruz.

### Ekobol hakkında teknik brifing almak veya süreci takip etmek için ne yapmalıyım?

Güncellemeler için ekobol.com adresini ziyaret edebilir veya otonom ticaret mimarisi ve özel entegrasyon ihtiyaçlarınız için Me the Tech iletişim sayfasından bize ulaşabilirsiniz.

## Akademik Makale ve Medya Analiz Platformu

Akademik Makale ve Medya Analiz Platformu, araştırma araçlarından farkı, gizlilik sınırları ve pilot başvurusu.

### Akademik Makale ve Medya Analiz Platformu kimler için geliştiriliyor?

Akademik Makale ve Medya Analiz Platformu; akademik makaleleri, öğrenci çalışmalarını veya medya iddialarını yüzeysel yapay zeka özetleri yerine denetlenebilir atıf ve kanıt zincirleriyle değerlendirmek isteyen eğitmenler ve araştırmacılar için tasarlanmıştır.

### Bu platform NotebookLM, Elicit veya Turnitin gibi araçlardan nasıl ayrılır?

NotebookLM ve Elicit bulut tabanlı özetleme/literatür taramasına, Turnitin ise metin benzerlik oranına odaklanır. Me the Tech platformu ise yerel gizlilik korumalı bir değerlendirme istasyonu olarak iddia haritalama, tam pasaj izlenebilirliği ve kaynaklar arası çelişki tespitine odaklanır.

### Platform yayımlanmamış akademik metinleri ve öğrenci çalışmalarını nasıl korur?

Akademik Makale ve Medya Analiz Platformu yerel gizlilik korumalı bir çalışma istasyonu olarak çalışır. Kaynak belgeler, iddia grafikleri ve değerlendirme kayıtları yerel kontrol altında tutulur ve üçüncü taraf eğitim havuzlarına aktarılmaz.

### İddia haritalama standart bir yapay zeka PDF özetleyicisinden neden daha güvenilirdir?

Standart özetleyiciler metni akıcı ama dayanağı belirsiz paragraflara sıkıştırır. İddia haritalama her ifadeyi tam kaynak pasajına bağlar, atıf zincirini görünür kılar ve kanıtların nerede uyuştuğunu, nerede çeliştiğini veya nerede kesildiğini açıkça gösterir.

### Platform hem Türkçe hem İngilizce akademik ve medya kaynaklarını destekler mi?

Evet. Analiz hattı Türkçe ve İngilizce akademik literatür ile medya metinlerinde özgün terminolojiyi ve kaynak alıntılarını bozmadan çalışacak şekilde tasarlanmıştır.

### Değerlendirme sırasında eğitmen veya araştırmacı kontrolü nasıl korunur?

Platform, insan kararını kapalı puanlarla ikame etmez. Her bulgu satır düzeyinde doğrulanabilir kaynak kanıtıyla sunulur; nihai değerlendirme ve onay her zaman eğitmende veya araştırmacıda kalır.

### Eğitmenler veya araştırma ekipleri pilot kullanıma nasıl başvurabilir?

Bu sayfadaki pilot kullanım başvuru formu üzerinden doğrudan talep iletebilir veya bölümünüzün değerlendirme sürecine uygun teknik tanıtım için Me the Tech ile iletişime geçebilirsiniz.
