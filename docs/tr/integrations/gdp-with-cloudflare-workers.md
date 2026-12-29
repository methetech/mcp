# GDP ile Cloudflare Workers

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/cloudflare/workers  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/cloudflare/workers](../../en/integrations/gdp-with-cloudflare-workers.md)  
> **MCP `doc_id`:** `gdp-with-cloudflare-workers` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Yayındaki Worker’ları ve rotalarını inceleyin. Sürüm yükleme ve etkinleştirmeyi önizleyin, uygulamanın kullandığı R2 ve KV kaynaklarını kontrol edin.

---

**Sürümler, rotalar ve depolama** — Yayındaki Worker’ları ve rotalarını inceleyin. Sürüm yükleme ve etkinleştirmeyi önizleyin, uygulamanın kullandığı R2 ve KV kaynaklarını kontrol edin.

## Teknik Bağlantı Özeti

- **Yön:** GDP Node → Cloudflare
- **Kanal:** `Cloudflare API`
- **Kimlik Doğrulama:** Cloudflare OAuth ve kapsamı sınırlı izinler
- **Yerel Yetki:** Bağlantı politikası ve canlı ortamı etkileyen veya yıkıcı işlemler için değişikliğe özel yerel onay
- **Anahtar GDP Araçları:** `inspect_cloudflare_workers_storage`, `manage_cloudflare_workers_storage`
- **Workers belgeleri:** https://developers.cloudflare.com/workers/ (Cloudflare belgeleri ürünü anlatır. Aşağıdaki akış GDP’nin inceleyebildiği ve değiştirebildiği işlemleri gösterir.)

## Nasıl Çalışır?

### 1. Çalışma ortamını inceleyin

Worker ayarlarını ve kaynak bağlantılarını gözden geçirin, ardından ilgili Cloudflare alanının rotalarını inceleyin.

### 2. Yüklemeyi ve etkinleştirmeyi inceleyin

Sürüm yüklemesini, belirli bir sürümü etkinleştirme işleminden ayrı önizleyin.

### 3. R2 ve KV kaynaklarını kontrol edin

R2 kovalarını ve nesnelerini, KV ad alanlarını ve anahtarlarını listeleyin. Kova oluşturma ve belirli KV anahtarlarını güncelleme gibi desteklenen işlemleri önizleyin.

### 4. Yayını doğrulayın

Değişiklik kaydını okuyun, etkin sürümü ve hedef rotayı kontrol edin.

## Adım Adım Kurulum

### 1. 1. GDP Node’u seçin

Cloudflare Platform’u destekleyen çevrimiçi bir GDP Node seçin. MCP istemcinizde change_cloud aracının start_cloudflare_connection işlemiyle bağlantıyı o cihazda başlatın.

### 2. 2. Tarayıcıda yetki verin

Yetkilendirme bağlantısını açın, Cloudflare hesabını seçin ve iş akışınıza gereken izinleri verin. Bağlantı ayarlarını GDP cihazında onaylayın.

### 3. 3. Salt okunur incelemeyle başlayın

Bağlantı durumunu kontrol edin ve hedef kaynağı inceleyin. Değişiklik gerekiyorsa önizlemeyi gözden geçirin, uygulama sonrasında durumu yeniden doğrulayın.

## Örnek Başlangıç İstemleri

- **Worker’ı incele:** "GDP ile [betik] Worker’ının ayarlarını ve kaynak bağlantılarını göster, [alan kimliği] içindeki rotalarını listele. Değişiklik yapma."
- **Sürüm etkinleştirmeyi önizle:** "[betik] Worker’ı için [sürüm kimliği] sürümünün etkinleştirilmesini önizle. Hedefi ve önizleme kaydını göster, ardından inceleme için dur."

## Araçlar Arası Devir (Handoff) Senaryoları

### Bağlı D1 şemasını kontrol edin
- **Akış:** Worker bağlantıları → İncele → D1 şeması
- Sürümü onaylamadan önce bağlı veritabanını belirleyin ve şemasını inceleyin.

### Pages ön yüzünü ayrıca doğrulayın
- **Akış:** Worker sürümü → Doğrula → Pages yayını
- Ön yüz ayrı yayımlanan bir Worker’ı çağırıyorsa ön yüzün yayınını da kontrol edin.

## Yerel Güvenlik ve Yetki Sınırları

- Canlı ortam değişiklikleri GDP cihazındaki değişikliğe özel yerel SHA-256 onayına veya yapılandırdığınız Güvenli Bulut Otopilotu yetkisine uyar; yıkıcı işlemler ve apex/MX/NS DNS kayıtları her zaman açık insan onayı gerektirir.
- Kullanılabilir işlemleri Cloudflare izinleri ve cihazdaki bağlantı politikası belirler.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Cloudflare ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

GDP’de Worker sürümleri, rotaları ve depolaması.

### Sürüm yüklemek onu etkinleştirir mi?

GDP yükleme ve etkinleştirmeyi ayrı işlemler olarak sunar. Etkinleştirme önizlemesi yayımlanacak sürümü belirler.

### R2 ve KV’de neyi inceleyebilirim?

GDP, R2 kovalarını ve nesnelerini, KV ad alanlarını ve anahtarlarını listeleyebilir. Erişilebilecek kaynakları Cloudflare bağlantınızın kapsamı belirler.

### Worker sürümü yüklemek için ne gerekir?

GDP’ye Worker adını, onaylı depoyu, derlenmiş ESM dosyasının depo içindeki yolunu ve beklenen SHA-256 özetini verin. Yükleme önizlemesi o dosyaya bağlıdır.

### Bir rotayı hangi Worker’ın karşıladığını nasıl kontrol ederim?

Cloudflare alan kimliği için Worker rotalarını listeleyin ve eşleşen rota desenini bulun. Bağlı Worker’ın yayın bilgilerini kontrol edin, ardından hizmet veren sürümü doğrulamak için gerçek adresi sınayın.

### Bir Worker rotasını değiştirmek için ne gerekir?

Cloudflare alan kimliğini, rota desenini ve hedef Worker adını vererek değişikliği önizleyin. İşlemden sonra rota listesini ve gerçek adresi kontrol edin.

### Hangi depolama değişikliklerini önizleyebilirim?

Gerekli izinlerle R2 kovası veya KV ad alanı oluşturmayı ve belirli bir KV anahtarına yazmayı ya da onu silmeyi önizleyebilirsiniz. KV yazma işleminde geçerlilik süresi de belirtebilirsiniz.
