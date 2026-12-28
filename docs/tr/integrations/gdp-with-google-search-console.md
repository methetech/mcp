# GDP ile Search Console

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/search-console  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/search-console](../../en/integrations/gdp-with-google-search-console.md)  
> **MCP `doc_id`:** `gdp-with-google-search-console` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Google’ın bir URL hakkında ne bildirdiğini ve hangi standart adresi seçtiğini görün. Mülkünüzün tıklamalarını, gösterimlerini ve arama sorgularını karşılaştırın.

---

**Dizine ekleme, arama performansı ve site haritaları** — Google’ın bir URL hakkında ne bildirdiğini ve hangi standart adresi seçtiğini görün. Mülkünüzün tıklamalarını, gösterimlerini ve arama sorgularını karşılaştırın.

## Teknik Bağlantı Özeti

- **Yön:** GDP → Google API’leri
- **Kanal:** `GDP MCP gateway`
- **Kimlik Doğrulama:** Kapsamı sınırlı Google bağlantısı
- **Yerel Yetki:** Google izinleri · değişikliklerde önizleme ve onay
- **Anahtar GDP Araçları:** `inspect_google_web`, `manage_google_web`
- **Search Console belgeleri:** https://developers.google.com/search/docs/monitor-debug/search-console-start (Bu akışı kendi kaynağınızda denemek için aşağıdaki GDP kurulumundan başlayın.)

## Nasıl Çalışır?

### 1. Bir URL’yi inceleyin

Dizine ekleme durumunu, bildirilen standart adresi ve mevcut zengin sonuç tanılarını okuyun.

### 2. Arama verisini karşılaştırın

Tarih aralığı seçin. Sorguya veya URL’ye göre tıklama, gösterim, tıklama oranı ve konumu karşılaştırın.

### 3. Aynı sorguda görünen URL’leri bulun

Aynı sorguda birden fazla URL görünüyor mu bakın. Sitede değişiklik yapmadan önce bu sayfaları tek tek inceleyin.

### 4. Site haritasını gözden geçirin

Gönderilen site haritalarını listeleyin. Gerekirse seçili mülk için site haritası gönderimini önizleyin.

## Adım Adım Kurulum

### 1. 1. Google hesabınızı bağlayın

GDP bağlantı akışında kaynağa erişimi olan Google hesabıyla ilgili izinleri verin.

### 2. 2. Kaynağı belirleyin

Erişilebilir Search Console mülklerini listeleyin ve tam URL’yi kapsayan mülkü seçin.

### 3. 3. İlk incelemeyi çalıştırın

Sitenin genel ölçümlerine geçmeden önce URL Denetleme sonucundaki dizine ekleme durumunu ve standart adresi okuyun.

## Örnek Başlangıç İstemleri

- **URL’yi araştır:** "[mülk] Search Console mülkünde [URL] adresini incele. Dizine ekleme durumunu ve Google’ın bildirdiği standart adresi göster. Değişiklik yapma."
- **Sorguları karşılaştır:** "[mülk] için son 28 günün sorgu ve sayfa verilerini çıkar. Birden fazla URL’nin göründüğü sorguları işaretle ve URL başına tıklama ve gösterimi göster."

## Araçlar Arası Devir (Handoff) Senaryoları

### Aynı URL’nin performansını kontrol edin
- **Akış:** Dizin → Aynı URL → Performans
- Aynı sayfayı Lighthouse ile ölçün ve varsa CrUX verisiyle karşılaştırın.

### Tıklama sonrasını inceleyin
- **Akış:** Arama tıklamaları → Aynı URL → GA4 raporu
- Aynı dönem için doğru GA4 mülkünde ilgili sayfanın raporunu okuyun.

## Yerel Güvenlik ve Yetki Sınırları

- GDP’nin hangi hesapları ve kaynakları okuyabileceğini Google izinleri belirler.
- Site haritası gönderiminde ayrı bir önizleme ve onay kullanılır. Dizine ekleme durumunu Google kendi takviminde bildirir.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Arama mülkleri, URL denetimi ve site haritaları.

### Mülküm neden görünmüyor?

GDP’nin hangi Google hesabına bağlı olduğunu ve hesabın mülkü Search Console’da görebildiğini doğrulayın.

### Hangi URL’yi denetlemeliyim?

Teşhis etmek istediğiniz tam URL’yi ve bu adresi kapsayan Search Console mülkünü kullanın.

### Google’ın seçtiği standart URL’yi görebilir miyim?

Bilgi mevcutsa URL Denetleme sonucunda Google’ın bildirdiği standart adresi okuyun.

### Raporda neden yalnızca bazı satırlar var?

Filtreleri, boyutları ve istenen satır sınırını kontrol edin. Daha odaklı inceleme için tarih veya sayfa ölçütlerini daraltın.

### GDP üzerinden site haritası gönderebilir miyim?

Evet. Tam site haritası URL’sini ve hedef mülkü önizleyin. Onaylanan isteği uygulayıp site haritası listesini tekrar kontrol edin.
