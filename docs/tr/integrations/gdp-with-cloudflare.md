# GDP ile Cloudflare — Pages, D1 ve Workers

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/cloudflare  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/cloudflare](../../en/integrations/gdp-with-cloudflare.md)  
> **MCP `doc_id`:** `gdp-with-cloudflare` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Cloudflare Pages, D1 ve Workers kaynaklarını GDP ile inceleyin. Değişiklikleri önizleyin, canlı ortam onaylarını yönetin ve sonucu doğrulayın.

---

Cloudflare projelerinizi GDP ile inceleyin, değişiklikleri önizleyin ve sonucu doğrulayın. Neyin istendiğini, onaylandığını ve uygulandığını aynı akışta takip edin.

GDP Node üzerindeki Cloudflare bağlantısıyla Pages yayınlarını, D1 şema değişikliklerini ve Workers sürümlerini verilen izinler kapsamında takip edin.

## Bağlantı Modları

- Kapsamı sınırlı OAuth
- İnceleme ve önizleme
- Canlı ortam için yerel onay

## Bir Pages yayınını geri alın

### Etkin yayını bulun

Pages projesini inceleyin. Etkin yayının kimliğini ve dönmek istediğiniz sürümü belirleyin.

### Geri dönüşü önizleyin

Önizlemede projeyi ve hedef yayını kontrol edin. Canlı ortamda geri dönüş için bu isteği GDP cihazında onaylayın.

### Yayındaki sürümü doğrulayın

Değişiklik kaydını okuyun, etkin yayını yeniden kontrol edin ve kullanıcıların ziyaret ettiği adresi açın.

## Pages ↔ D1 Köprüsü

Pages projesinin yapılandırmasını inceleyin. D1 veritabanı kimliğini de verirseniz şemayı ve geri yükleme noktasını aynı incelemede görün.

- **Pages:** Proje, yayınlar ve kaynak bağlantıları (`gdp-with-cloudflare-pages`)
- **GDP proje incelemesi:** `audit_project_stack`
- **D1:** Veritabanı şeması ve geri yükleme noktası (`gdp-with-cloudflare-d1`)

## Ürün ve Araç Sayfaları

- **Pages** (`gdp-with-cloudflare-pages`): Yayınları, proje ayarlarını ve kaynak bağlantılarını inceleyin. Yayın veya geri dönüş işlemini önizleyin. — https://mcp.methe.tech/gdp/ile/cloudflare/pages
- **D1** (`gdp-with-cloudflare-d1`): Şemayı ve geçiş geçmişini inceleyin. Sıralı SQL geçişlerini, parametreli koşullu D1 yazımlarını veya Time Travel geri yüklemesini önizleyin. — https://mcp.methe.tech/gdp/ile/cloudflare/d1
- **Workers** (`gdp-with-cloudflare-workers`): Workers, rotalar ve depolamayı inceleyin. Sürüm yüklemeyi veya etkinleştirmeyi önizleyin. — https://mcp.methe.tech/gdp/ile/cloudflare/workers

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Cloudflare ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

GDP’de Cloudflare erişimi ve onayları.

### GDP ile hangi Cloudflare ürünlerini kullanabilirim?

Entegrasyon Pages, D1, Workers, R2, KV ve belirli alan, DNS, önbellek, güvenlik ve analiz işlemlerini destekler. Kullanılabilir işlemleri bağlantı izinleriniz belirler.

### Salt okunur izinlerle bağlanabilir miyim?

Evet. İncelemek istediğiniz Cloudflare ürünleri için okuma izinlerini seçin. Sonradan değişiklik yapmanız gerekirse ilgili işlemlerin ek izinlerini inceleyip yetkilendirin.

### OAuth bağlantısının hazır olduğunu nasıl anlarım?

Tarayıcıda erişim izni verdikten sonra aynı GDP Node için bağlantı durumunu kontrol edin. Bağlantı etkinleşince o Cloudflare hesabında görmeyi beklediğiniz bir kaynağı listeleyin.

### Birden fazla Cloudflare hesabını kullanabilir miyim?

Evet. GDP Node üzerindeki bağlantıları listeleyin ve doğru hesabın bağlantı kimliğini seçin. Tek etkin Cloudflare Platform bağlantısı varsa GDP okuma işlemlerinde onu otomatik seçebilir. Değişiklik önizlemelerinde bağlantı kimliği gerekir.

### Yerel onay ne zaman gerekir?

Canlı ortam değişiklikleri GDP cihazındaki değişikliğe özel yerel SHA-256 onayına veya yapılandırdığınız Güvenli Bulut Otopilotu yetkisine uyar; yıkıcı işlemler ve apex/MX/NS DNS kayıtları her zaman açık insan onayı gerektirir.

### Önizleme Cloudflare’da değişiklik yapar mı?

Önizleme, gözden geçirilecek işlemi kaydeder. Eşleşen isteğin uygulanması ayrı bir adımdır.

### Önizlemeyi inceledikten sonra hedefi değiştirirsem ne olur?

Güncel istek için yeni bir önizleme oluşturun. Uygulama adımı, eşleşen önizlemenin istek kimliğini ve SHA-256 özetini kullanır. Yerel onay gerektiğinde onay tam olarak o değişiklik için verilir.

### İşlem yanıt vermeyi keserse neyi kontrol etmeliyim?

İlk isteğin kimliğiyle değişiklik kaydını açın, ardından hedef kaynağı yeniden okuyup Cloudflare’ın bildirdiği duruma bakın. Yeni istek göndermeden önce iki sonucu birlikte değerlendirip yapılacak iş kalıp kalmadığını belirleyin.

### Önbelleği belirli adresler için temizleyebilir miyim?

Evet. Cloudflare alanını ve temizlemek istediğiniz tam URL’leri vererek önizleme oluşturun. İsteği uygulamadan önce adres listesini kontrol edin.
