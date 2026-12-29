# GDP ile Cloudflare Pages

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/cloudflare/pages  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/cloudflare/pages](../../en/integrations/gdp-with-cloudflare-pages.md)  
> **MCP `doc_id`:** `gdp-with-cloudflare-pages` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Etkin yayını bulun, önizleme ve canlı ortam bağlantılarını inceleyin. Yeniden yayınlama veya geri dönüş isteğini uygulamadan önce gözden geçirin.

---

**Yayınlar ve bağlantılar** — Etkin yayını bulun, önizleme ve canlı ortam bağlantılarını inceleyin. Yeniden yayınlama veya geri dönüş isteğini uygulamadan önce gözden geçirin.

## Teknik Bağlantı Özeti

- **Yön:** GDP Node → Cloudflare
- **Kanal:** `Cloudflare API`
- **Kimlik Doğrulama:** Cloudflare OAuth ve kapsamı sınırlı izinler
- **Yerel Yetki:** Bağlantı politikası ve canlı ortamı etkileyen veya yıkıcı işlemler için değişikliğe özel yerel onay
- **Anahtar GDP Araçları:** `inspect_cloudflare_d1_pages`, `manage_cloudflare_d1_pages`
- **Pages belgeleri:** https://developers.cloudflare.com/pages/ (Cloudflare belgeleri ürünü anlatır. Aşağıdaki akış GDP’nin inceleyebildiği ve değiştirebildiği işlemleri gösterir.)

## Nasıl Çalışır?

### 1. Projeyi inceleyin

Seçilen Pages projesinin yapılandırmasını, yayınlarını ve özel alan adlarını okuyun.

### 2. Kaynak bağlantılarını karşılaştırın

Önizleme ve canlı ortamı ayrı ayrı kontrol edin. Gizli değişkenler için yalnızca adlar gösterilir.

### 3. Değişikliği önizleyin

Yayın başlatmadan veya geri dönmeden önce projeyi, ortamı ve işlem hedefini doğrulayın.

### 4. Yayındaki adresi doğrulayın

Değişiklik kaydını okuyun, yayın durumunu kontrol edin ve kullanıcıların eriştiği adresi doğrulayın.

## Adım Adım Kurulum

### 1. 1. GDP Node’u seçin

Cloudflare Platform’u destekleyen çevrimiçi bir GDP Node seçin. MCP istemcinizde change_cloud aracının start_cloudflare_connection işlemiyle bağlantıyı o cihazda başlatın.

### 2. 2. Tarayıcıda yetki verin

Yetkilendirme bağlantısını açın, Cloudflare hesabını seçin ve iş akışınıza gereken izinleri verin. Bağlantı ayarlarını GDP cihazında onaylayın.

### 3. 3. Salt okunur incelemeyle başlayın

Bağlantı durumunu kontrol edin ve hedef kaynağı inceleyin. Değişiklik gerekiyorsa önizlemeyi gözden geçirin, uygulama sonrasında durumu yeniden doğrulayın.

## Örnek Başlangıç İstemleri

- **Pages projesini incele:** "GDP ile [proje] adlı Pages projemi incele. Etkin yayını ve önizleme ile canlı ortam kaynak bağlantılarını göster. Değişiklik yapma."
- **Geri dönüşü incele:** "[proje] için [yayın kimliği] sürümüne geri dönüşü önizle. Mevcut ve hedef sürümü göster, ardından inceleme için dur."

## Araçlar Arası Devir (Handoff) Senaryoları

### Pages’in bağlı olduğu veritabanını kontrol edin
- **Akış:** Pages bağlantıları → İncele → D1 şeması
- Veritabanı şemasını incelemeden önce D1 kaynak bağlantısını belirleyin.

### Rotayı sunan Worker’ı inceleyin
- **Akış:** Rota → İncele → Worker sürümü
- Rota ayrı bir Worker kullanıyorsa onu ve yayındaki sürümünü inceleyin.

## Yerel Güvenlik ve Yetki Sınırları

- Canlı ortam değişiklikleri GDP cihazındaki değişikliğe özel yerel SHA-256 onayına veya yapılandırdığınız Güvenli Bulut Otopilotu yetkisine uyar; yıkıcı işlemler ve apex/MX/NS DNS kayıtları her zaman açık insan onayı gerektirir.
- Kullanılabilir işlemleri Cloudflare izinleri ve cihazdaki bağlantı politikası belirler.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Cloudflare ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

GDP’de Pages yayınları ve bağlantıları.

### Bir yayının hizmet verdiğini nasıl doğrularım?

Değişiklik kaydını okuyun ve yayını tekrar sorgulayın. Kullanıcıya sunulan sürümü doğrulamak için beklenen adresi ayrıca kontrol edin.

### D1 veritabanını Pages ile birlikte inceleyebilir miyim?

Evet. Proje incelemesine Pages proje adını ve D1 veritabanı kimliğini verin.

### Bir kaynak bağlantısını yalnızca önizleme ortamında değiştirebilir miyim?

Evet. Bağlantı değişikliğini hazırlarken önizleme ortamını seçin ve işlemden sonra aynı ortamı doğrulayın. GDP, D1, R2 ve KV bağlantılarıyla düz metin ortam değişkenlerini destekler.

### GDP, Pages gizli değişkenlerinin değerlerini gösterir mi?

Proje incelemesi, yapılandırmayı doğrulayabilmeniz için gizli değişkenlerin adlarını gösterir. Değerler Cloudflare’da gizli kalır.

### Bir yayını yeniden denemek veya geri almak için ne gerekir?

Yeniden deneme için Pages projesini ve yeniden çalıştırılacak yayın kimliğini belirtin. Geri dönüş için dönmek istediğiniz yayının kimliğini seçin. Eşleşen önizlemeyi uyguladıktan sonra hangi yayının hizmet verdiğini kontrol edin.

### GDP üzerinden özel alan adı bağlayabilir miyim?

Evet. Seçtiğiniz Pages projesine özel alan adı ekleme işlemini önizleyin. Değişikliği uyguladıktan sonra projenin alan adı listesindeki durumu ve adresin açılıp açılmadığını kontrol edin.
