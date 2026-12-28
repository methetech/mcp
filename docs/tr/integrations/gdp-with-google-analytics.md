# GDP ile Google Analytics

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/analytics  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/analytics](../../en/integrations/gdp-with-google-analytics.md)  
> **MCP `doc_id`:** `gdp-with-google-analytics` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Seçtiğiniz mülk ve dönem için GA4 raporlarını okuyun. Yayın veya ölçüm kontrolü sırasında son etkinliği gerçek zamanlı verilerle inceleyin.

---

**GA4 raporları ve gerçek zamanlı veriler** — Seçtiğiniz mülk ve dönem için GA4 raporlarını okuyun. Yayın veya ölçüm kontrolü sırasında son etkinliği gerçek zamanlı verilerle inceleyin.

## Teknik Bağlantı Özeti

- **Yön:** GDP → Google API’leri
- **Kanal:** `GDP MCP gateway`
- **Kimlik Doğrulama:** Kapsamı sınırlı Google bağlantısı
- **Yerel Yetki:** Salt okunur inceleme
- **Anahtar GDP Araçları:** `inspect_google_web`
- **Google Analytics belgeleri:** https://developers.google.com/analytics/devguides/reporting/data/v1 (Bu akışı kendi kaynağınızda denemek için aşağıdaki GDP kurulumundan başlayın.)

## Nasıl Çalışır?

### 1. GA4 mülkünü belirleyin

Farklı ortamların trafiğini karşılaştırmadan önce mülk kimliğini doğrulayın.

### 2. Kapsamı belirli bir rapor okuyun

Seçtiğiniz tarih aralığı ve sayfa yolu için oturumları ve etkin kullanıcıları karşılaştırın.

### 3. Gerçek zamanlı etkinliği okuyun

Son etkinliğin seçili mülke ulaşıp ulaşmadığını gerçek zamanlı raporla kontrol edin.

### 4. Raporun sınırlarını değerlendirin

Veriyle bildirilen tarih aralığını, gruplamayı, satır sınırını ve varsa örnekleme bilgisini inceleyin.

## Adım Adım Kurulum

### 1. 1. Google hesabınızı bağlayın

GDP bağlantı akışında kaynağa erişimi olan Google hesabıyla ilgili izinleri verin.

### 2. 2. Kaynağı belirleyin

GA4 mülklerini listeleyin ve test ettiğiniz siteyi veya uygulamayı ölçen mülkün kimliğini seçin.

### 3. 3. İlk incelemeyi çalıştırın

Bir sayfa yolu için kısa rapor çalıştırın. Tarihleri, gruplamayı ve gereken metrikleri seçin.

## Örnek Başlangıç İstemleri

- **Bir sayfayı incele:** "GA4 [kimlik] mülkünde [sayfa yolu] için son 28 gündeki oturumları ve etkin kullanıcıları göster. Filtreleri ve varsa örnekleme bilgisini belirt."
- **Son etkinliği kontrol et:** "GA4 [kimlik] mülkünün gerçek zamanlı etkinliğini oku. Mevcut gözlemin toplamlarını ve gruplamasını göster."

## Araçlar Arası Devir (Handoff) Senaryoları

### Veriyi toplayan etiketleri kontrol edin
- **Akış:** GA4 bulgusu → İncele → GTM çalışma alanı
- Ölçümler eksik veya çift görünüyorsa ilgili GTM kapsayıcısını ve çalışma alanını inceleyin.

### Organik görünürlüğü karşılaştırın
- **Akış:** GA4 raporu → Aynı dönem → Search Console
- Aynı dönem için Search Console gösterim ve tıklamalarını kontrol edin. İki rapordaki ölçümleri kendi tanımlarıyla değerlendirin.

## Yerel Güvenlik ve Yetki Sınırları

- GDP’nin hangi hesapları ve kaynakları okuyabileceğini Google izinleri belirler.
- GDP’nin Analytics akışı GA4 verisi okur. Ölçüm değişiklikleri ilgili sitede veya Tag Manager çalışma alanında yapılır.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

GA4 mülkleri, rapor kapsamı ve gerçek zamanlı veriler.

### GDP’ye hangi kimliği vermeliyim?

Raporlarını okumak istediğiniz sitenin veya uygulamanın GA4 mülk kimliğini verin.

### Yalnızca tek bir sayfanın verisini okuyabilir miyim?

Evet. Sayfa yolu filtresini kullanın ve filtrenin tam bir yolu mu yoksa bir yol grubunu mu kapsadığını doğrulayın.

### Gerçek zamanlı raporu ne zaman kullanmalıyım?

Seçili mülkteki son etkinliği gözlemlemek için kullanın. Kontrollü bir ölçüm testi buna örnektir.

### İki raporu nasıl karşılaştırırım?

Mülkü, tarihleri, sayfa filtrelerini ve metrik tanımlarını eşitleyin. Satır sınırını ve varsa örnekleme bilgisini kontrol edin.

### Bu akıştan ölçüm kurulumumu değiştirebilir miyim?

Analytics akışı rapor okur. Etiket değişiklikleri için yetkili Tag Manager çalışma alanını veya ilgili site yapılandırmasını kullanın.
