# GDP Fiyatlandırma ve Gateway Planları (Free, Lite, Plus, Pro, Kurumsal)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/fiyatlandirma  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/pricing](../../en/reference/gdp-pricing.md)  
> **MCP `doc_id`:** `gdp-pricing` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

%0 yapay zekâ model komisyonuyla Free ($0), Lite ($2/ay), Plus ($5/ay), Pro ($10/ay) ve Kurumsal plan karşılaştırması, Gateway Token limitleri ve SSS.

---

GDP Gateway Token, tüm bilgisayarlarınız arasında paylaşılan tek aylık GDP kaynak bütçesidir; yapay zeka model token’ı değildir. Her planda temel GDP araçları, yerel güvenlik kontrolleri ve aylık araç çağrı sayısı kotası olmadan kullanım dahildir; ücretli planlar aylık Gateway Token bütçesini, kayıtlı ve bağlı bilgisayar sayısını, eşzamanlı aktif iş kapasitesini ve kuyruk önceliğini artırır.

## Plan Karşılaştırma Tablosu

| Plan | Aylık | Yıllık | Aylık Gateway Token | Bağlı Bilgisayar | Aktif İş (Garantili / Burst) | Maks. Kuyruk | Öncelik |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Free** | $0/ay | $0 | 15M | 3 | 1 / 4 | 25 | Topluluk önceliği |
| **Lite** | $2/ay | $20/yıl | 40M | 6 | 2 / 8 | 100 | Hızlı öncelik |
| **Plus** | $5/ay | $50/yıl | 130M | 12 | 4 / 12 | 250 | Yüksek öncelik |
| **Pro** | $10/ay | $100/yıl | 280M | 24 | 8 / 20 | 1,000 | En yüksek öncelik |
| **Kurumsal** | Özel | Özel | Özel | Custom | Custom / Custom | Custom | Özel öncelik |

## Plan Ayrıntıları

### Free ($0/ay)

GDP Desktop’ta yerel onay güvenliği ve depolarınızı yapay zeka istemcilerine bağlayan barındırılan MCP erişimi.

- Başlangıç düzeyi aylık kullanım
- Küçük çoklu bilgisayar kurulumu
- Temel paralel iş kapasitesi
- Uygun olduğunda ek kapasite
- Topluluk kuyruk önceliği

### Lite ($2/ay)

Ev, ofis ve dizüstü bilgisayarlarındaki repolar arasında düzenli geçiş yapan bireysel geliştiriciler için.

- Daha fazla aylık kullanım
- Daha fazla kayıtlı ve bağlı bilgisayar
- Daha fazla garantili paralel iş
- Daha fazla ek iş kapasitesi
- Daha hızlı kuyruk önceliği

### Plus ($5/ay)

Günlük çoklu cihaz kodlama, test ve doğrulama döngülerini kesintisiz yürüten mühendisler için tasarlandı.

- Daha geniş aylık kullanım bütçesi
- Daha geniş bilgisayar kapasitesi
- Daha yüksek garantili paralel kapasite
- Daha yüksek ek iş kapasitesi
- Daha yüksek kuyruk önceliği

### Pro ($10/ay)

Yoğun çoklu depo orkestrasyonu, paralel alt-ajan iş akışları ve geniş cihaz filoları için geliştirildi.

- En geniş standart aylık bütçe
- En yüksek standart bilgisayar kapasitesi
- En yüksek garantili paralel kapasite
- En yüksek ek iş kapasitesi
- En yüksek standart kuyruk önceliği

### Kurumsal (Özel)

Özel altyapı, kurum içi güvenlik yönetişimi ve denetim garantisi isteyen ekipler için özel kurulum.

- Kendi altyapınızda MCP Gateway kurulumu ve izole D1/Durable Object veri katmanı
- Özel veri saklama süreleri, ekip geneli Blocked Commands ve denetim kanıt akışları
- Ayrılmış Gateway Token bütçeleri, özel filo limitleri ve kuruma özel öncelik SLA’sı


## Sıkça Sorulan Sorular

GDP Cloud planları, Gateway Token, doğru plan seçimi, abonelik iptali ve iade politikası hakkında yanıtlar.

### Ücretli GDP Cloud planları OpenAI, Anthropic veya Gemini API kullanımımı kapsar mı?

Hayır. Ücretli GDP Cloud planları yapay zeka model token erişimini içermez veya yeniden satmaz. Mevcut ChatGPT, Claude veya desteklenen aboneliklerinizi doğrudan kullanırsınız; ücretli planlar yalnızca yönetilen mcp.methe.tech Gateway kapasitesini, oturum sayısını ve önceliği belirler.

### Ücretsiz ($0/ay) GDP planında neler yer alır?

GDP Free ($0/ay); kredi kartı veya aylık çağrı sayısı kotası olmadan tüm temel GDP araçlarını, kendi onay politikanız altında yerel GDP Desktop yürütmesini, 3’e kadar kayıtlı ve eşzamanlı bağlı bilgisayarı, hesap genelinde paylaşılan aylık 15.000.000 GDP Gateway Token bütçesini (yapay zeka model token’ı değildir), 1 garantili aktif işi (4’e kadar esnek) ve topluluk kuyruk önceliğini içerir.

### Free, Lite ($2), Plus ($5) ve Pro ($10) planları arasında nasıl seçim yapmalıyım?

Tüm planlar temel araç setini ve yerel güvenlik kontrollerini içerir. Başlangıç için Free ($0/ay, 15M Gateway Token, 3 bilgisayar, 1 garantili aktif iş), düzenli kullanım için Lite ($2/ay, 40M Gateway Token, 6 bilgisayar, 2 garantili aktif iş), günlük çoklu cihaz geliştirme için Plus ($5/ay, 130M Gateway Token, 12 bilgisayar, 4 garantili aktif iş), filo ölçeğinde yoğun çalışmalar için Pro ($10/ay, 280M Gateway Token, 24 bilgisayar, 8 garantili aktif iş) uygundur.

### Aylık Gateway Token, bağlı bilgisayar sayısı ve aktif iş kapasitesi neyi belirler?

GDP Gateway Token tüm bilgisayarlarınız arasında paylaşılan tek aylık kaynak bütçesidir; yapay zeka model token’ı veya araç çağrı sayacı değildir. Bağlı bilgisayar limiti (Free 3, Lite 6, Plus 12, Pro 24) aynı anda kaç makinenin çevrimiçi kalabileceğini; hesap geneli aktif iş limiti ise (1/2/4/8 garantili, 4/8/12/20 esnek) aynı anda kaç işin yürütüleceğini belirler.

### Yıllık faturalandırma aylık ödemeye göre ne kadar avantaj sağlar?

Yıllık GDP Cloud faturalandırması aylık ödemeye kıyasla 2 ay avantaj sağlar: Lite aylık $2 veya yıllık $20, Plus aylık $5 veya yıllık $50, Pro ise aylık $10 veya yıllık $100 olarak ücretlendirilir.

### GDP Cloud aboneliğimi nasıl iptal edebilir veya değiştirebilirim?

Uygun GDP Cloud aboneliklerini Me the Tech profilinizdeki faturalandırma bağlantısıyla ödeme sağlayıcısının barındırılan portalından yönetebilir veya iptal edebilirsiniz. Normal iptal gelecek yenilemeleri durdurur ve ücretli erişim dönem sonuna kadar devam eder.

### GDP Cloud için iade talepleri nasıl değerlendirilir?

Yayımlanmış İade ve İptal Politikamız kapsamında çift çekim, faturalama hatası veya Me the Tech kaynaklı çözülemeyen maddi hizmet aksaklıkları katı bir iade-yok kuralıyla reddedilmez ve somut duruma göre incelenir; normal iptal sonrası kalan süre otomatik iade edilmez.

### GDP Kurumsal (Enterprise) planı ne zaman tercih edilmelidir?

Kendi altyapısında barındırma, ayrılmış Gateway kapasitesi, özel veri saklama süreleri, ekip geneli politika yönetimi ve denetim akışları gerektiren ekipler için GDP Enterprise kapsamı en doğru seçenektir.
