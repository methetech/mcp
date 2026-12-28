# GDP ile Tag Manager

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/tag-manager  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/tag-manager](../../en/integrations/gdp-with-google-tag-manager.md)  
> **MCP `doc_id`:** `gdp-with-google-tag-manager` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Tag Manager kapsayıcılarını, çalışma alanlarını, etiketleri, tetikleyicileri ve değişkenleri inceleyin. Kapsayıcı sürümünü yayımlamadan önce değişikliği tam olarak görün.

---

**Kapsayıcılar, çalışma alanı değişiklikleri ve yayın** — Tag Manager kapsayıcılarını, çalışma alanlarını, etiketleri, tetikleyicileri ve değişkenleri inceleyin. Kapsayıcı sürümünü yayımlamadan önce değişikliği tam olarak görün.

## Teknik Bağlantı Özeti

- **Yön:** GDP → Google API’leri
- **Kanal:** `GDP MCP gateway`
- **Kimlik Doğrulama:** Kapsamı sınırlı Google bağlantısı
- **Yerel Yetki:** Google izinleri · değişikliklerde önizleme ve onay
- **Anahtar GDP Araçları:** `inspect_google_web`, `manage_google_web`
- **Tag Manager belgeleri:** https://developers.google.com/tag-platform/tag-manager/api/v2 (Bu akışı kendi kaynağınızda denemek için aşağıdaki GDP kurulumundan başlayın.)

## Nasıl Çalışır?

### 1. Çalışma alanını inceleyin

Seçili çalışma alanındaki etiketleri, tetikleyicileri ve değişkenleri listeleyin.

### 2. Düzenlemeyi önizleyin

Oluşturma veya güncelleme isteğinde çalışma alanını, varlık türünü ve hedef kimliğini gözden geçirin.

### 3. Yayını ayrıca inceleyin

Sürüm yayınını ayrı bir istek olarak hazırlayın. Canlı JavaScript yayımlamak açık onay gerektirir.

### 4. Ölçümü doğrulayın

Oluşan kapsayıcı sürümünü okuyun ve beklenen etkinliği kullandığınız ölçüm mülkünde kontrol edin.

## Adım Adım Kurulum

### 1. 1. Google hesabınızı bağlayın

GDP bağlantı akışında kaynağa erişimi olan Google hesabıyla ilgili izinleri verin.

### 2. 2. Kaynağı belirleyin

İnceleyeceğiniz ortamın hesap, kapsayıcı ve çalışma alanı kimliklerini seçin.

### 3. 3. İlk incelemeyi çalıştırın

Çalışma alanını inceleyin ve değişiklik hazırlamadan önce ilgili etiketi, tetikleyiciyi veya değişkeni belirleyin.

## Örnek Başlangıç İstemleri

- **Çalışma alanı envanterini çıkar:** "GTM [hesap kimliği], [kapsayıcı kimliği] ve [çalışma alanı kimliği] için etiketleri, tetikleyicileri ve değişkenleri listele. Değişiklik yapma."
- **Sürüm yayınını incele:** "[kapsayıcı kimliği] içindeki GTM [sürüm kimliği] yayınını önizle. Tam hedefi göster ve uygulamadan önce dur."

## Araçlar Arası Devir (Handoff) Senaryoları

### Etkinliği GA4’te doğrulayın
- **Akış:** GTM değişikliği → Seçilen mülk → GA4 gerçek zamanlı
- Kontrollü etiket testinden sonra hedef GA4 mülkündeki son etkinliği kontrol edin.

### Etiket yayını sonrası sayfayı ölçün
- **Akış:** GTM yayını → Aynı URL → Performans
- Performansı incelerken yayın öncesi ve sonrası aynı URL ve cihaz türünü karşılaştırın.

## Yerel Güvenlik ve Yetki Sınırları

- GDP’nin hangi hesapları ve kaynakları okuyabileceğini Google izinleri belirler.
- Çalışma alanı düzenlemesi ve canlı yayının önizlemeleri ayrıdır. İşlemi onaylamadan önce seçili kapsayıcının yetkisini doğrulayın.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

GTM hesapları, çalışma alanları ve canlı yayın.

### Hangi çalışma alanını inceliyorum?

Etiketleri incelemeden önce Google hesabını, kapsayıcı ve çalışma alanı kimliğini hedef ortamla eşleştirin.

### Tetikleyicileri ve değişkenleri listeleyebilir miyim?

Evet. Seçili çalışma alanını inceleyerek etiketleri, tetikleyicileri ve değişkenleri okuyun.

### Çalışma alanını güncellemek canlı kodu yayımlar mı?

Çalışma alanını düzenleme ve sürümü yayımlama ayrı işlemlerdir. Sürüm yayını için canlı yayın önizlemesini ve açık onayı kullanın.

### Yayın önizlemesinde neyi doğrulamalıyım?

Yayımlayacağınız kapsayıcıyı ve sürümü doğrulayın, ardından sürümün içeriğini gözden geçirin.

### Bir etkinliğin toplandığını nasıl kontrol ederim?

Etiketi kontrollü koşullarda test edin ve hedef ölçüm mülkündeki son etkinliği gözlemleyin.
