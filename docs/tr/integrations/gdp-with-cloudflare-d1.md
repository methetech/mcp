# GDP ile Cloudflare D1

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/cloudflare/d1  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/cloudflare/d1](../../en/integrations/gdp-with-cloudflare-d1.md)  
> **MCP `doc_id`:** `gdp-with-cloudflare-d1` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

D1 şemasını ve geçiş kayıtlarını inceleyin, deponuzdaki sıralı SQL geçişlerini veya korumalı koşullu D1 yazımlarını (veritabanı saati, çoklu tablo EXISTS ve CAS önkoşulları) önizleyin ve Time Travel geri yüklemesini gözden geçirin.

---

**Şema, geçiş, koşullu SQL ve geri yükleme** — D1 şemasını ve geçiş kayıtlarını inceleyin, deponuzdaki sıralı SQL geçişlerini veya korumalı koşullu D1 yazımlarını (veritabanı saati, çoklu tablo EXISTS ve CAS önkoşulları) önizleyin ve Time Travel geri yüklemesini gözden geçirin.

## Teknik Bağlantı Özeti

- **Yön:** GDP Node → Cloudflare
- **Kanal:** `Cloudflare API`
- **Kimlik Doğrulama:** Cloudflare OAuth ve kapsamı sınırlı izinler
- **Yerel Yetki:** Bağlantı politikası ve canlı ortamı etkileyen veya yıkıcı işlemler için değişikliğe özel yerel onay
- **Anahtar GDP Araçları:** `inspect_cloudflare_d1_pages`, `manage_cloudflare_d1_pages`
- **D1 belgeleri:** https://developers.cloudflare.com/d1/ (Cloudflare belgeleri ürünü anlatır. Aşağıdaki akış GDP’nin inceleyebildiği ve değiştirebildiği işlemleri gösterir.)

## Nasıl Çalışır?

### 1. Şema bilgilerini inceleyin

Değişiklik planlamadan önce seçilen veritabanının tablolarını, dizinlerini ve ilişkilerini okuyun.

### 2. Geçiş geçmişini inceleyin

Geçiş kayıtlarını deponuzdaki sıralı SQL dosyalarıyla karşılaştırın.

### 3. Geri yüklemeyi önizleyin

Mevcut Time Travel noktasını inceleyin ve seçtiğiniz noktaya geri yüklemeyi önizleyin.

### 4. Şemayı yeniden kontrol edin

Değişiklik kaydını okuyun, ardından güncel şemayı ve geçiş kayıtlarını kontrol edin.

## Adım Adım Kurulum

### 1. 1. GDP Node’u seçin

Cloudflare Platform’u destekleyen çevrimiçi bir GDP Node seçin. MCP istemcinizde change_cloud aracının start_cloudflare_connection işlemiyle bağlantıyı o cihazda başlatın.

### 2. 2. Tarayıcıda yetki verin

Yetkilendirme bağlantısını açın, Cloudflare hesabını seçin ve iş akışınıza gereken izinleri verin. Bağlantı ayarlarını GDP cihazında onaylayın.

### 3. 3. Salt okunur incelemeyle başlayın

Bağlantı durumunu kontrol edin ve hedef kaynağı inceleyin. Değişiklik gerekiyorsa önizlemeyi gözden geçirin, uygulama sonrasında durumu yeniden doğrulayın.

## Örnek Başlangıç İstemleri

- **Şemayı ve geçmişi incele:** "GDP ile [veritabanı kimliği] D1 veritabanının şemasını ve geçiş geçmişini incele. Değişiklik yapmadan tabloları ve son kayıtlı geçişi bildir."
- **Geçişi önizle:** "[depo] içindeki [dosya yolları] sıralı SQL geçişlerini [veritabanı kimliği] D1 veritabanı için önizle. Hedefi ve önizleme kaydını göster, ardından inceleme için dur."

## Araçlar Arası Devir (Handoff) Senaryoları

### Pages ortamını kontrol edin
- **Akış:** Veritabanı kimliği → İncele → Pages bağlantıları
- Veritabanı kimliğini hedef ortamın Pages kaynak bağlantısıyla eşleştirin.

### Şemaya bağlı yayını planlayın
- **Akış:** D1 şeması → Doğrula → Worker sürümü
- Değişen şemayı kullanacak Worker sürümünü inceleyin.

## Yerel Güvenlik ve Yetki Sınırları

- Canlı ortam değişiklikleri GDP cihazındaki değişikliğe özel yerel SHA-256 onayına veya yapılandırdığınız Güvenli Bulut Otopilotu yetkisine uyar; yıkıcı işlemler ve apex/MX/NS DNS kayıtları her zaman açık insan onayı gerektirir.
- Kullanılabilir işlemleri Cloudflare izinleri ve cihazdaki bağlantı politikası belirler.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Cloudflare ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

GDP’de D1 geçiş ve geri yükleme akışları.

### Geçiş dosyaları nereden gelir?

GDP, hedef cihazdaki onaylı bir depodan seçtiğiniz sıralı SQL dosyalarını okur.

### Geri yükleme önizlemesi neyi gösterir?

Geri yükleme uygulanmadan önce hedef veritabanını ve inceleyeceğiniz Time Travel noktasını gösterir.

### Veritabanını değiştirmeden tek bir tabloyu inceleyebilir miyim?

Evet. Veritabanı kimliğini ve tablonun tam adını belirtin. Şema incelemesiyle sütunları, dizinleri ve yabancı anahtarları görebilirsiniz.

### Hangi SQL geçişlerinin beklediğini nasıl bulurum?

Veritabanının geçiş geçmişini inceleyin. GDP’ye onaylı depoyu ve geçiş dizinini vererek kayıtlı geçişlerle SQL dosyalarını karşılaştırın.

### Belirli bir zaman için Time Travel noktası bulabilir miyim?

Evet. GDP’ye veritabanı kimliğini ve ISO 8601 biçiminde zaman damgasını verin. Cloudflare’ın döndürdüğü noktayı geri yükleme önizlemesinde kullanmadan önce kontrol edin.

### Yarıda kesilen geçişi nasıl kontrol ederim?

İlk değişiklik kaydını açın. Geçiş yarıda kaldıysa veya sonucu doğrulanamadıysa GDP’den durumu salt okunur olarak yeniden kontrol etmesini isteyin. GDP, geçiş kayıtlarını, şema öğelerinin sayısını ve Time Travel noktasını karşılaştırır.
