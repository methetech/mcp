# GDP Araçları: CLOUDFLARE PLATFORMU (6 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-cloudflare.md)  
> **MCP `doc_id`:** `gdp-tools-cloudflare` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

CLOUDFLARE PLATFORMU grubundaki 6 GDP aracı: inspect_cloudflare_d1_pages, manage_cloudflare_d1_pages, inspect_cloudflare_workers_storage, manage_cloudflare_workers_storage, inspect_cloudflare_edge, manage_cloudflare_edge.

---

GDP Tool Atlas grubu **CLOUDFLARE PLATFORMU** kapsamındaki **6 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## inspect_cloudflare_d1_pages

D1 şema, migration ve Time Travel bookmark; Pages proje, alan adı ve binding bilgilerini inceler; değişiklikleri önizler ve alındıları okur.

- **Politika Sınırı:** Çevrimiçi düğümde yerel onaylı Cloudflare bağlantısı; yazma veya gizli değer yok.
- **Girdiler:** operation, node_id; gerektiğinde connection_id, database_id, project_name, request_id.
- **Çıktılar:** Sınırlı envanter, stack denetimi, alındı veya SHA-256 önizleme.
- **İş Akışı Rolü:** Değişiklik öncesinde D1/Pages yığınını denetle.
- **Kullanım rehberi:** Cloudflare D1 ve Pages’i inceleyin ve yönetin (`help-cloudflare-d1-pages`)
- **Kullanım rehberi:** Cloudflare D1 satırlarını ve Pages dağıtım tanılamasını inceleyin (`help-cloudflare-rows-and-deployment-diagnostics`)

## manage_cloudflare_d1_pages

Onaylı D1 veritabanı oluşturma, depo sınırlı migration, bookmark geri yükleme, Pages proje/binding/dağıtım/alan adı işlemlerini uygular.

- **Politika Sınırı:** Kesin eşleşen önizleme SHA-256; üretim ve yıkıcı işlemlerde açık yerel SHA-256 onayı gerekir.
- **Girdiler:** operation, node_id, connection_id, request_id, sha256; gerekirse environment.
- **Çıktılar:** Bulut değişiklik alındısı.
- **İş Akışı Rolü:** Kesin değişikliği önizle, onayla, uygula ve uzlaştır.
- **Kullanım rehberi:** Cloudflare D1 ve Pages’i inceleyin ve yönetin (`help-cloudflare-d1-pages`)

## inspect_cloudflare_workers_storage

Workers, route, KV namespace/key ve R2 bucket/object bilgilerini inceler; çalışma zamanını denetler, değişiklikleri önizler ve alındıları okur.

- **Politika Sınırı:** Yerel Cloudflare bağlantı izinleri altında salt okunur veya önizleme.
- **Girdiler:** operation, node_id; connection_id, script_name, namespace_id, bucket_name veya request_id.
- **Çıktılar:** Çalışma zamanı envanteri, sınırlı denetim, alındı veya SHA-256 önizleme.
- **İş Akışı Rolü:** Değişiklik öncesi çalışma zamanı topolojisini incele.
- **Kullanım rehberi:** Cloudflare Workers, KV ve R2’yi inceleyin (`help-cloudflare-workers-storage`)

## manage_cloudflare_workers_storage

Önizlenmiş Worker sürüm yükleme/etkinleştirme, route güncelleme, KV namespace/key değişiklikleri ve R2 bucket oluşturma işlemlerini uygular.

- **Politika Sınırı:** Kesin önizleme SHA-256; yerel üretim/yıkıcı işlem onayı.
- **Girdiler:** operation, node_id, connection_id, request_id, sha256; işleme özgü value.
- **Çıktılar:** Bulut değişiklik alındısı.
- **İş Akışı Rolü:** İncelenmiş çalışma zamanı veya depolama değişikliğini uygula.
- **Kullanım rehberi:** Cloudflare Workers, KV ve R2’yi inceleyin (`help-cloudflare-workers-storage`)

## inspect_cloudflare_edge

Zone, DNS, önbellek, SSL, WAF, yönlendirme, Turnstile sitekey, analitik ve denetim kayıtlarını inceler; edge değişikliklerini önizler.

- **Politika Sınırı:** Yerel onaylı okuma/önizleme; gizli değer içermez.
- **Girdiler:** operation, node_id; connection_id, zone_id, request_id veya sorgu filtreleri.
- **Çıktılar:** Zone sağlık denetimi, sınırlı üst veri veya önizleme özeti.
- **İş Akışı Rolü:** Değişiklik öncesi edge ve güvenlik yapılandırmasını değerlendir.
- **Kullanım rehberi:** Cloudflare DNS, önbellek ve Edge’i denetleyin (`help-cloudflare-edge`)

## manage_cloudflare_edge

İncelenmiş DNS, önbellek, zone, WAF, yönlendirme ve Turnstile değişikliklerini uygular.

- **Politika Sınırı:** Kesin önizleme SHA-256; apex/MX/NS, üretim ve yıkıcı yazmalarda açık yerel onay gerekir.
- **Girdiler:** operation, node_id, connection_id, request_id, sha256; gerekirse environment.
- **Çıktılar:** Bulut değişiklik alındısı.
- **İş Akışı Rolü:** Kesin onaylı edge işlemini uygula ve sonucunu uzlaştır.
- **Kullanım rehberi:** Cloudflare DNS, önbellek ve Edge’i denetleyin (`help-cloudflare-edge`)
