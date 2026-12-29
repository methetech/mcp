# GDP ile Business Profile

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/business-profile  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/business-profile](../../en/integrations/gdp-with-google-business-profile.md)  
> **MCP `doc_id`:** `gdp-with-google-business-profile` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Doğru Google İşletme Profili konumunu seçin, yorumları ve yerel performansı inceleyin. Yorum yanıtlarını veya çalışma saatlerini güncellemeden önce gözden geçirin.

---

**Konumlar, yorumlar ve yerel performans** — Doğru Google İşletme Profili konumunu seçin, yorumları ve yerel performansı inceleyin. Yorum yanıtlarını veya çalışma saatlerini güncellemeden önce gözden geçirin.

## Teknik Bağlantı Özeti

- **Yön:** GDP → Google API’leri
- **Kanal:** `GDP MCP gateway`
- **Kimlik Doğrulama:** Kapsamı sınırlı Google bağlantısı
- **Yerel Yetki:** Google izinleri · değişikliklerde önizleme ve onay
- **Anahtar GDP Araçları:** `inspect_google_commerce`, `manage_google_commerce`
- **Business Profile belgeleri:** https://developers.google.com/my-business (Bu akışı kendi kaynağınızda denemek için aşağıdaki GDP kurulumundan başlayın.)

## Nasıl Çalışır?

### 1. Konumu seçin

Profili incelemeden önce Google hesabını, işletme kaydını ve adresi doğrulayın.

### 2. Müşteri yorumlarını inceleyin

Erişilebilen yorumları listeleyin ve işletmenin henüz yanıt vermediklerini belirleyin.

### 3. Yerel görünürlüğü okuyun

Seçtiğiniz konum ve dönem için mevcut Arama ve Haritalar performans verilerini inceleyin.

### 4. Herkese açık güncellemeyi önizleyin

Yanıt, gönderi veya çalışma saati değişikliğinde uygulamadan önce tam konumu ve yayımlanacak metni veya saatleri inceleyin.

## Adım Adım Kurulum

### 1. 1. Google hesabınızı bağlayın

GDP bağlantı akışında kaynağa erişimi olan Google hesabıyla ilgili izinleri verin.

### 2. 2. Kaynağı belirleyin

Yetkili İşletme Profili hesabını seçin. Okuma veya düzenleme yapmadan önce konum kimliğini doğrulayın.

### 3. 3. İlk incelemeyi çalıştırın

Erişilebilir konumları listeleyin ve seçili konumun yorumlarıyla performansını salt okunur olarak inceleyin.

## Örnek Başlangıç İstemleri

- **Bir konumu incele:** "İşletme Profili [kimlik] konumunu incele. Yanıtlanmamış yorumları ve son 30 günün mevcut performans metriklerini listele. Değişiklik yapma."
- **İşletme yanıtını önizle:** "[konum] içindeki [tam yorum] için şu işletme yanıtını önizle: [yanıt]. Tam hedefi ve metni göster. Yayımlamadan önce onay bekle."

## Araçlar Arası Devir (Handoff) Senaryoları

### Konumun web sayfasını Arama’da kontrol edin
- **Akış:** İşletme Profili → Aynı URL → URL denetimi
- Profil sitenizdeki bir konum sayfasına bağlantı veriyorsa o sayfayı Search Console’da inceleyin.

### Konumun web etkinliğini inceleyin
- **Akış:** Konum sayfası → Aynı URL → GA4 raporu
- Sitede ölçüm kurulmuşsa GA4’te eşleşen sayfa yolunu inceleyin.

## Yerel Güvenlik ve Yetki Sınırları

- GDP’nin hangi hesapları ve kaynakları okuyabileceğini Google izinleri belirler.
- Yanıtlar, gönderiler ve çalışma saatleri herkese açık olabilir. Uygulamadan önce ilgili konumu ve tam önizlemeyi doğrulayın.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Konum erişimi, yorumlar ve herkese açık güncellemeler.

### Konum neden görünmüyor?

Yetkili Google hesabını, işletme kaydının erişim izinlerini ve bağlantıda İşletme Profili API erişiminin olup olmadığını kontrol edin.

### Yanıt bekleyen yorumları bulabilir miyim?

Evet. Seçili konumun yorumlarını okuyun ve yalnızca yanıtlanmamış yorumları gösteren filtreyi isteyin.

### Yanıt önizlemesi metni yayımlar mı?

Önizleme hedef yorumu ve yanıt metnini gösterir. Yayın için eşleşen onaylı isteği uygulamak gerekir.

### Çalışma saatlerini güncelleyebilir miyim?

Evet, gerekli izinlerle. Tam konumu ve yeni saatleri önizleyin, ardından güncellemeyi uygulayıp gösterilen sonucu kontrol edin.

### Yerel performansı nasıl karşılaştırırım?

Her karşılaştırmada konumu, tarih aralığını ve metrikleri eşleştirin. Google’ın döndürdüğü veri kapsamını kontrol edin.
