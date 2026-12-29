# GDP Araçları: CLOUDFLARE PLATFORMU (6 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-cloudflare.md)  
> **MCP `doc_id`:** `gdp-tools-cloudflare` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

CLOUDFLARE PLATFORMU grubundaki 6 GDP aracı: inspect_cloudflare_d1_pages, manage_cloudflare_d1_pages, inspect_cloudflare_workers_storage, manage_cloudflare_workers_storage, inspect_cloudflare_edge, manage_cloudflare_edge.

---

GDP Tool Atlas grubu **CLOUDFLARE PLATFORMU** kapsamındaki **6 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## inspect_cloudflare_d1_pages

D1 şema, migration, salt okunur SQL grupları ve Time Travel yer imlerini; Pages proje, alan adı, dağıtım/günlük ve binding bilgilerini inceler; tek satır CAS, parametreli koşullu D1 SQL (veritabanı saati ve çoklu tablo EXISTS korumalı) veya Pages değişikliklerini yapılandırılabilir preview_ttl_seconds (varsayılan 24 saat) ile önizler.

- **Politika Sınırı:** Çevrimiçi düğümde yerel onaylı Cloudflare bağlantısı; yazma veya gizli değer yok.
- **Girdiler:** operation, node_id; gerektiğinde connection_id, database_id, project_name, request_id, mutation_sql, sql_params, precondition_sql, postcondition_sql, preview_ttl_seconds.
- **Çıktılar:** Sınırlı envanter, stack denetimi, alındı veya SHA-256 önizleme.
- **İş Akışı Rolü:** Değişiklik öncesinde D1/Pages yığınını denetle ve korumalı SQL/dağıtım önizlemesi üret.
- **Kullanım rehberi:** Cloudflare D1 ve Pages’i inceleyin ve yönetin (`help-cloudflare-d1-pages`)
- **Kullanım rehberi:** Cloudflare D1 satırlarını, koşullu SQL’i ve Pages dağıtım tanılamasını inceleyin (`help-cloudflare-rows-and-deployment-diagnostics`)
- **Kullanım rehberi:** Güvenli Bulut Otopilotu, kalıcı token ve toplu onayları yapılandırın (`help-cloudflare-safe-autopilot`)
- **Kullanım rehberi:** Koşullu ve atomik Cloudflare D1 SQL değişiklikleri çalıştırın (`help-cloudflare-d1-conditional-sql`)

## manage_cloudflare_d1_pages

Onaylı D1 veritabanı oluşturma, depo sınırlı migration, yer imi geri yükleme, tek satır CAS veya parametreli koşullu D1 SQL yazımları ve Pages proje/binding/dağıtım/alan adı işlemlerini uygular.

- **Politika Sınırı:** Kesin eşleşen önizleme SHA-256; GDP cihazındaki yerel SHA-256 onayına veya kapsamlı Güvenli Bulut Otopilotu politikasına uyar.
- **Girdiler:** operation, node_id, connection_id, request_id, sha256; gerekirse environment.
- **Çıktılar:** Etkilenen satır ve sonkoşul doğrulamalı bulut değişiklik alındısı.
- **İş Akışı Rolü:** Kesin değişikliği önizle, onayla, uygula ve uzlaştır.
- **Kullanım rehberi:** Cloudflare D1 ve Pages’i inceleyin ve yönetin (`help-cloudflare-d1-pages`)
- **Kullanım rehberi:** Cloudflare D1 satırlarını, koşullu SQL’i ve Pages dağıtım tanılamasını inceleyin (`help-cloudflare-rows-and-deployment-diagnostics`)
- **Kullanım rehberi:** Güvenli Bulut Otopilotu, kalıcı token ve toplu onayları yapılandırın (`help-cloudflare-safe-autopilot`)
- **Kullanım rehberi:** Koşullu ve atomik Cloudflare D1 SQL değişiklikleri çalıştırın (`help-cloudflare-d1-conditional-sql`)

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

Zone, DNS (RFC 9460 SVCB/HTTPS DNS-AID kayıtları dahil), önbellek, SSL, WAF, yönlendirme, Turnstile sitekey, analitik ve denetim kayıtlarını inceler; çoklu URL yapay zekâ ajan hazırlık denetimi (audit_agent_readiness) çalıştırır; yapılandırılabilir preview_ttl_seconds ile edge değişikliklerini önizler.

- **Politika Sınırı:** Yerel onaylı okuma/önizleme (audit_agent_readiness genel HTTPS üzerinde OAuth gerektirmeden çalışır); gizli değer içermez.
- **Girdiler:** operation, node_id; connection_id, zone_id, target_urls, scan_profile, request_id, preview_ttl_seconds veya sorgu filtreleri.
- **Çıktılar:** Zone sağlık denetimi, L1-L5 ajan hazırlık raporu, sınırlı üst veri veya SHA-256 önizleme özeti.
- **İş Akışı Rolü:** Değişiklik öncesi edge, güvenlik ve yapay zekâ ajan hazırlığını değerlendir.
- **Kullanım rehberi:** Cloudflare DNS, önbellek ve Edge kurallarını denetleyip yönetin (`help-cloudflare-edge`)
- **Kullanım rehberi:** Güvenli Bulut Otopilotu, kalıcı token ve toplu onayları yapılandırın (`help-cloudflare-safe-autopilot`)
- **Kullanım rehberi:** Seviye 1-5 yapay zekâ ajan web hazırlığını ve DNS-AID keşfini denetleyin (`help-agent-ready-web-surfaces`)

## manage_cloudflare_edge

İncelenmiş DNS (SVCB/HTTPS dahil), önbellek temizleme/ayar, zone, WAF, yönlendirme ve Turnstile değişikliklerini uygular.

- **Politika Sınırı:** Kesin önizleme SHA-256; yerel SHA-256 onayına veya kapsamlı Güvenli Bulut Otopilotu politikasına uyar (apex/MX/NS ve yıkıcı yazmalar her zaman açık insan onayı gerektirir).
- **Girdiler:** operation, node_id, connection_id, request_id, sha256; gerekirse environment.
- **Çıktılar:** Bulut değişiklik alındısı.
- **İş Akışı Rolü:** Kesin onaylı edge işlemini uygula ve sonucunu uzlaştır.
- **Kullanım rehberi:** Cloudflare DNS, önbellek ve Edge kurallarını denetleyip yönetin (`help-cloudflare-edge`)
- **Kullanım rehberi:** Güvenli Bulut Otopilotu, kalıcı token ve toplu onayları yapılandırın (`help-cloudflare-safe-autopilot`)
- **Kullanım rehberi:** Seviye 1-5 yapay zekâ ajan web hazırlığını ve DNS-AID keşfini denetleyin (`help-agent-ready-web-surfaces`)
