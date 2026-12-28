# GDP ile Merchant Center

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/merchant-center  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/merchant-center](../../en/integrations/gdp-with-google-merchant-center.md)  
> **MCP `doc_id`:** `gdp-with-google-merchant-center` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Ürünlerin neden reddedildiğini inceleyin, uygun ürünleri veya raporları karşılaştırın ve katalog değişikliğini uygulamadan önce önizleyin.

---

**Ürünler, ürün sorunları ve promosyonlar** — Ürünlerin neden reddedildiğini inceleyin, uygun ürünleri veya raporları karşılaştırın ve katalog değişikliğini uygulamadan önce önizleyin.

## Teknik Bağlantı Özeti

- **Yön:** GDP → Google API’leri
- **Kanal:** `GDP MCP gateway`
- **Kimlik Doğrulama:** Kapsamı sınırlı Google bağlantısı
- **Yerel Yetki:** Google izinleri · değişikliklerde önizleme ve onay
- **Anahtar GDP Araçları:** `inspect_google_commerce`, `manage_google_commerce`
- **Merchant Center belgeleri:** https://developers.google.com/merchant/api/overview (Bu akışı kendi kaynağınızda denemek için aşağıdaki GDP kurulumundan başlayın.)

## Nasıl Çalışır?

### 1. Kataloğu inceleyin

Hesabın ürünlerini listeleyin ve kataloğun ne kadarının sonuçta yer aldığını kontrol edin.

### 2. Ürün sorunlarını okuyun

Etkilenen her ürün için bildirilen sorunu ve varsa fiyat karşılaştırmalarını inceleyin.

### 3. Güncellemeyi önizleyin

Tam hesap, ürün ve veri kaynağını seçin. Ürün veya promosyon değişikliğini onaydan önce inceleyin.

### 4. Ürün durumunu tekrar kontrol edin

Değişiklikten sonra ürünü ve tanı bilgilerini yeniden okuyun. Google’ın ilk sorunu hâlâ bildirip bildirmediğine bakın.

## Adım Adım Kurulum

### 1. 1. Google hesabınızı bağlayın

GDP bağlantı akışında kaynağa erişimi olan Google hesabıyla ilgili izinleri verin.

### 2. 2. Kaynağı belirleyin

Merchant Center hesap kimliğini seçin. Güncellemede tam ürünü ve Merchant API veri kaynağını belirleyin.

### 3. 3. İlk incelemeyi çalıştırın

Önce ürün reddi incelemesini çalıştırın. Hangi ürünlerin incelendiğini ve her biri için bildirilen sorunu kaydedin.

## Örnek Başlangıç İstemleri

- **Reddedilen ürünleri incele:** "Merchant [kimlik] hesabında reddedilen ürünleri incele. Hangi ürünlerin tarandığını, Google’ın bildirdiği sorunları ve sonuç sınırlarını göster. Değişiklik yapma."
- **Ürün güncellemesini önizle:** "[veri kaynağı] ile Merchant [kimlik] hesabındaki [ürün] için istenen güncellemeyi önizle. Hedefi ve alanları gösterip onay için dur."

## Araçlar Arası Devir (Handoff) Senaryoları

### Ürün sayfasını inceleyin
- **Akış:** Merchant ürünü → Aynı URL → URL denetimi
- Ürün sayfasında bir sorun varsa listedeki URL’yi uygun Search Console mülkünde inceleyin.

### Ürün sayfasındaki etkinliği inceleyin
- **Akış:** Merchant bulgusu → Aynı URL → GA4 raporu
- Listeleme sorunu çözüldükten sonra trafiği incelemek için GA4 mülkünü ve sayfa raporunu kullanın.

## Yerel Güvenlik ve Yetki Sınırları

- GDP’nin hangi hesapları ve kaynakları okuyabileceğini Google izinleri belirler.
- Katalog güncellemesi eşleşen onaylı önizlemeyi kullanır. Uygulamadan sonra Google’daki ürün durumunu ayrıca kontrol edin.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Merchant hesapları, ürün retleri ve katalog değişiklikleri.

### Bir ürünün neden reddedildiğini görebilir miyim?

Evet. Merchant hesabındaki ürün retlerini inceleyip Google’ın tam ürün için bildirdiği sorunu kontrol edin.

### İnceleme tüm kataloğu kapsar mı?

Sonuç belirli bir sınırla döner. Hesabın tamamıyla ilgili değerlendirme yapmadan önce kaç ürünün incelendiğine bakın.

### Ürün güncellemesinde hangi veri kaynağını kullanmalıyım?

İlgili ürünün tam Merchant API veri kaynağını kullanın ve değişiklik önizlemesinde doğrulayın.

### Bir promosyonu inceleyebilir miyim?

Hesabın erişebildiği promosyonları listeleyin. Desteklenen bir promosyon değişikliğini uygulamadan önce tam hedefiyle önizleyin.

### Üründeki sorunun giderildiğini nasıl anlarım?

Ürünü ve güncel tanı bilgilerini tekrar okuyun. İlk sorun için Google’ın bildirdiği yeni durumu gözden geçirin.
