# Güvenli Bulut Otopilotu, kalıcı token ve toplu onayları yapılandırın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/cloudflare-guvenli-otopilot-ve-onaylar/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/cloudflare-safe-autopilot-and-approvals/](../../en/help/help-cloudflare-safe-autopilot.md)  
> **MCP `doc_id`:** `help-cloudflare-safe-autopilot` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Süreli Güvenli Bulut Otopilotu yetkileri, 24 saat-7 gün önizleme TTL süresi, kalıcı yerel API token’ları ve toplu 127.0.0.1 onay ekranlarıyla tekrarlayan bulut onaylarını güvenle azaltın.

---

## Güvenli Bulut Otopilotu modunu ve süreli yetki penceresini seçin

Rutin ve geri alınabilir Cloudflare değişikliklerini yerel güvenlik sınırlarını kaldırmadan tarayıcı onayı olmadan yürütmek için **Güvenli Bulut Otopilotunu** kullanın. GDP Desktop veya GDP Web **Ayarlar → Otomasyon** ekranından (ya da `gdp cloud autopilot status|set|lease|revoke` CLI komutuyla) `provider_broker.cloudflare_autopilot_mode` ayarını belirleyin:

- **`Strict (Manual Review)`** *(varsayılan)*: Her değiştirici bulut önizlemesi uygulama öncesinde açık yerel onay gerektirir.
- **`Safe Prod Auto (Reversible + Snapshots)`**: Değişiklik öncesi geri alma anlık görüntüsü alarak geri alınabilir alt alan adı DNS kayıtlarını, önbellek temizlemelerini, zone/önbellek ayarlarını, WAF ve yönlendirme kurallarını, Pages dağıtımlarını ve gizli olmayan ortam değişkenlerini otomatik yürütür.
- **`Full Cloud HMB (Requires Lease + HMB)`**: Hem **Hold My Beer** hem de etkin bir süreli yetki penceresi açıkken tüm geri alınabilir Cloudflare işlemlerini kapsar.

Süreli yetki pencereleri (`1 saat`, `8 saat`, önerilen `24 saat` veya `7 gün`) süre dolduğunda otomatik olarak `Strict` moduna döner; 10 dakikalık devre kesici (`provider_broker.autopilot_max_changes_per_10m`, varsayılan `30`, aralık `1`–`200`) ise kontrolsüz döngüleri otomatik durdurur.

## Yerel token’ları kalıcı kılın ve önizleme geçerlilik süresini uzatın

Kısa ömürlü OAuth belirteçleri ve dar onay pencereleri çok adımlı üretim dağıtımlarını böler. İki yerel kontrol, kimlik bilgilerini MCP’ye veya yapay zekâ modellerine açmadan bu sürtünmeyi kaldırır:

- **Kalıcı kapsamlı API token (`gdp cloud token-connect`)**: En dar yetkili bir Cloudflare API token’ını doğrudan yerel `127.0.0.1` ekranından kaydedin. GDP bu anahtarı Windows DPAPI, macOS Keychain veya Linux Secret Service ile mühürler; böylece yenileme belirteci (refresh token) vermeyen OAuth akışlarında dahi uzun oturumlar kesilmez. Tarayıcı OAuth kaydı (`start_cloudflare_connection`) da 30 dakikalık pencere sunar ve `change_cloud(operation="reconnect_provider")` ile yenilenebilir.
- **Ayarlanabilir önizleme ömrü (`preview_ttl_seconds`)**: Bekleyen Cloudflare ve Google Cloud önizlemeleri varsayılan olarak **24 saat** (`86400` sn) geçerlidir ve önizleme başına ya da `provider_broker.preview_default_ttl_seconds` üzerinden 5 dakikadan 7 güne (`604800` sn) kadar ayarlanabilir.

## Toplu onayları inceleyin ve aşılamayan sınırları bilin

Birbirine bağımlı Cloudflare ve Google Cloud değişiklikleri (örneğin D1 migrasyonu, Pages binding güncellemesi ve GCP Secret Manager adımı) birlikte kuyruğa alındığında ayrı ayrı sekmeler açmak yerine tek yerel `127.0.0.1` inceleme ekranından veya `gdp cloud review` / `gdp cloud approve --all-pending` komutuyla bekleyen önizlemeleri tek denetlenebilir paket halinde onaylayabilirsiniz.

**Hold My Beer** ve etkin bir **Güvenli Bulut Otopilotu** yetkisi açık olsa bile yüksek riskli işlemler asla otomatik yürütülmez: gizli değişken yazımları, apex (`@`) / `MX` / `NS` DNS değişiklikleri, yıkıcı veritabanı/proje/zone silmeleri, IAM yetki değişiklikleri ve **Acil Duraklatma** açıkken gelen her istek her zaman açık yerel insan onayına tabi kalır.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
