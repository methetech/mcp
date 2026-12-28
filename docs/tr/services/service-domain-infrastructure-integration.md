# Altyapı ve Entegrasyon

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/altyapi-entegrasyon/  
> **İngilizce Sürüm:** [https://methe.tech/services/infrastructure-integration/](../../en/services/service-domain-infrastructure-integration.md)  
> **MCP `doc_id`:** `service-domain-infrastructure-integration` · **Koleksiyon:** `services` · **Güncelleme:** 2026-12-26

İşi birbirine bağlayan API’ler, MCP araçları, servis entegrasyonları ve özel ya da hibrit ortamlar.

---

Model, ajan, uygulama ve veriyi gerçek işin bulunduğu sistemlere bağlıyor, ardından bu bağlantıları işletilebilir tutan çalışma altyapısını kuruyorum.

Bağlantı yetki değildir. Kimlik bilgisi, izin, hedef kimliği, eylem politikası ve kanıt ayrı konular olarak kalır.

## Hizmetler

- [Ajan Entegrasyonu ve Çalıştırma Altyapısı](https://methe.tech/hizmetler/altyapi-entegrasyon/ajan-entegrasyonu-ve-calistirma-altyapisi/)
- [MCP, Araç ve API Entegrasyonu](https://methe.tech/hizmetler/altyapi-entegrasyon/mcp-arac-ve-api-entegrasyonu/)
- [Özel, Hibrit ve Egemen Yapay Zeka Altyapısı](https://methe.tech/hizmetler/altyapi-entegrasyon/ozel-hibrit-ve-egemen-yapay-zeka-altyapisi/)
- [Uygulama ve Web Altyapısı](https://methe.tech/hizmetler/altyapi-entegrasyon/uygulama-ve-web-altyapisi/)

## Sıkça Sorulan Sorular

Altyapı ve Entegrasyon hizmet seçimi, MCP ve özel API farkı, bulut ile egemen yapay zeka barındırma kararları.

### Altyapı ve Entegrasyon altındaki dört hizmetten hangisini seçmeliyim?

Korumalı alan ve dayanıklı iş yürütme için Ajan Çalıştırma Altyapısı, istemcileri sistemlerinize bağlamak için MCP, Araç ve API Entegrasyonu, izole veya kendi sunucunuzda model çalıştırmak için Özel/Hibrit/Egemen Yapay Zeka, kenar bilişim ve web kararlılığı için Uygulama ve Web Altyapısını seçebilirsiniz.

### Her yapay zeka istemcisi için ayrı API kodu yazmak yerine neden MCP sunucusu kurmalıyız?

Model Context Protocol (MCP); ChatGPT, Claude ve IDE ajanları genelinde araç şemalarını, OAuth güvenliğini ve keşfi tek standartta toplar. Tek bir tip-güvenli MCP sınırını yönetmek yeni istemciler çıktığında kırılgan bağlantı kodunu ortadan kaldırır.

### Yönetilen bulut yapay zeka API servisleri ile özel/açık ağırlıklı barındırma arasında nasıl karar verilir?

Hız ve en üst muhakeme kalitesi öncelikliyse bölgesel kurumsal bulut API uç noktaları (Vertex AI vb.) uygundur. Katı veri yerleşimi, izole ağ güvenliği veya yüksek hacimde sabit maliyet gerektiğinde özel VPC veya adanmış GPU üzerinde açık ağırlıklı model barındırma tercih edilir.

### Ajan Çalıştırma Altyapısı pratikte hangi bileşenleri yönetir?

Ajanlar gerçek araçları çağırırken kuyruklama, kilit (lease), korumalı alan (sandbox), yetki kapsamı, tekrar deneme, zaman aşımı ve yapılandırılmış kanıt günlüklerini yöneten çalışma zamanı katmanıdır.

### Yapay zeka içermeyen standart web ve kenar altyapı projeleri de üstleniyor musunuz?

Evet, Uygulama ve Web Altyapısı yapay zeka olmadan kapsamlandırılabilir. Uygun olduğunda kenar işlem, veritabanı, önbellek ve tekrarlanabilir dağıtım kullanılabilir. Barındırma uyumluluğu, işletim gereksinimleri ve geri dönüş açıkça doğrulanır.

### Bağlı entegrasyonlarda API anahtarları ve yetki bilgileri nasıl korunur?

Ortak yönetici anahtarları yerine en az yetkili kapsamlı tokenlar, kullanıcı bazlı OAuth, kod deposu dışında gizli anahtar yönetimi, alan adı izin listeleri ve denetlenebilir işlem günlükleri uygulanır.
