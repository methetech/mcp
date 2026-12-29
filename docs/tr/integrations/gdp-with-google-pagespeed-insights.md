# GDP ile PageSpeed Insights

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/pagespeed-insights  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/pagespeed-insights](../../en/integrations/gdp-with-google-pagespeed-insights.md)  
> **MCP `doc_id`:** `gdp-with-google-pagespeed-insights` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Herkese açık bir URL’yi Lighthouse ile ölçün ve mevcut gerçek kullanıcı verilerini CrUX üzerinden görün. Neyi düzelteceğinize karar vermeden önce veri kapsamını ve cihazı kontrol edin.

---

**Lighthouse ve CrUX** — Herkese açık bir URL’yi Lighthouse ile ölçün ve mevcut gerçek kullanıcı verilerini CrUX üzerinden görün. Neyi düzelteceğinize karar vermeden önce veri kapsamını ve cihazı kontrol edin.

## Teknik Bağlantı Özeti

- **Yön:** GDP → Google API’leri
- **Kanal:** `GDP MCP gateway`
- **Kimlik Doğrulama:** Herkese açık URL · Google OAuth gerekmez
- **Yerel Yetki:** Salt okunur inceleme
- **Anahtar GDP Araçları:** `inspect_google_web`
- **PageSpeed Insights belgeleri:** https://developers.google.com/speed/docs/insights/v5/about (Bu akışı kendi kaynağınızda denemek için aşağıdaki GDP kurulumundan başlayın.)

## Nasıl Çalışır?

### 1. Laboratuvar ölçümünü çalıştırın

Seçilen cihazın Lighthouse ölçümünü okuyun ve tanı sonuçlarından yapılabilecek somut bir değişiklik belirleyin.

### 2. Saha verisini okuyun

Mevcut CrUX LCP, INP ve CLS ölçümlerini ve hangi kapsam için bildirildiklerini kontrol edin.

### 3. Eğilime bakın

Mevcut CrUX geçmişini isteyin ve aynı cihaz türüyle aynı kapsamdaki ölçümleri karşılaştırın.

### 4. Yayından sonra yeniden ölçün

Hizmet veren URL’yi aynı laboratuvar ayarlarıyla yeniden ölçün. Saha verisi varsa zaman içindeki değişimi takip edin.

## Adım Adım Kurulum

### 1. 1. Herkese açık bir URL ile başlayın

GDP’yi bağlı bir MCP istemcisinde açın. PageSpeed ve herkese açık CrUX verileri için Google hesabı bağlamanız gerekmez.

### 2. 2. Kaynağı belirleyin

Tam URL’yi verip mobil veya masaüstü ölçümünü seçin. Karşılaştırmada cihaz türünü ve URL’yi sabit tutun.

### 3. 3. İlk incelemeyi çalıştırın

PageSpeed ve CrUX incelemesini başlatın. Saha verisinin tam URL’ye mi yoksa kaynağın tamamına mı ait olduğunu kontrol edin.

## Örnek Başlangıç İstemleri

- **Mobil performansı ölç:** "[URL] için mobil PageSpeed ve CrUX ölçümü yap. Lighthouse ve CrUX sonuçlarını ayrı göster. Saha verisinin kapsamını ve eksik metrikleri belirt."
- **Masaüstüyle karşılaştır:** "Aynı [URL] adresini mobil ve masaüstünde ölç. Laboratuvar sonuçlarını karşılaştır, varsa CrUX eğilimlerini cihaz ve kapsam bazında göster."

## Araçlar Arası Devir (Handoff) Senaryoları

### URL’nin dizinde olup olmadığını kontrol edin
- **Akış:** Performans → Aynı URL → Dizin
- Dizine ekleme durumunu ve standart adresi görmek için aynı URL’yi Search Console’da inceleyin.

### Pages yayını sonrası performansı doğrulayın
- **Akış:** Pages yayını → Aynı URL → PageSpeed
- Herkese açık URL’deki ölçümleri karşılaştırmadan önce etkin Pages yayınını belirleyin.

## Yerel Güvenlik ve Yetki Sınırları

- Herkese açık performans ölçümleri için Google mülkü bağlamak gerekmez. CrUX kapsamı mevcut saha verisine bağlıdır.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Laboratuvar sonuçları, gerçek kullanıcı verisi ve kapsam.

### Google hesabı bağlamam gerekir mi?

PageSpeed ve CrUX akışı için herkese açık URL yeterlidir. Özel Search Console veya GA4 verisini eklemek yetkili bağlantı gerektirir.

### Lighthouse ve CrUX sonuçları neden farklı?

Lighthouse laboratuvar ölçümü yapar. CrUX mevcut gerçek kullanıcı gözlemlerini zaman içinde birleştirir.

### URL’m için neden saha verisi yok?

Sonuçtaki veri kapsamını kontrol edin. CrUX tüm kaynak için veri sunabilir veya istenen kapsam için yeterli saha verisine sahip olmayabilir.

### Mobil ve masaüstünü karşılaştırabilir miyim?

İki stratejiyi aynı URL’de çalıştırın. Karşılaştırmada cihaz türünü ve saha verisinin kapsamını gösterin.

### Performans düzeltmesini nasıl doğrularım?

Yayındaki URL’yi eşleşen laboratuvar ayarlarıyla yeniden ölçün. Saha sonuçlarını veri geldikçe takip edin.
