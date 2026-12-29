# Cloudflare D1 satırlarını, koşullu SQL’i ve Pages dağıtım tanılamasını inceleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/cloudflare-d1-satirlari-ve-pages-dagitimlarini-dogrulama/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/verify-cloudflare-d1-rows-and-pages-deployments/](../../en/help/help-cloudflare-rows-and-deployment-diagnostics.md)  
> **MCP `doc_id`:** `help-cloudflare-rows-and-deployment-diagnostics` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Belirsiz yazımları tekrarlamadan sınırlı satır okumaları, karşılaştırmalı satır veya koşullu SQL önizlemeleri ve onaylı üretim dağıtım tanılamasını kullanın.

---

## Veri okumadan önce onaylı tabloyu inceleyin

Kesin onaylı düğüm ve Cloudflare bağlantısıyla `inspect_cloud` veya `inspect_cloudflare_d1_pages` kullanın. `list_d1_databases` ve `inspect_d1_schema` veritabanı kimliğini, sütunları, dizinleri ve anahtarları belirler. `inspect_cloud` üzerindeki `query_d1_rows` yerelde onaylı tablo/sütunlardan en çok 50 satır (16 sütun ve dört eşitlik filtresi) döndürür; `inspect_cloudflare_d1_pages` üzerindeki `query_d1_readonly` ise parametreli `SELECT` / `WITH … SELECT` toplulaştırmalarını veya tek çağrıda en fazla 4 salt okunur sorgu grubunu destekler. Her iki okuma yüzeyi de yazma, DDL, `PRAGMA` veya gizli değer açılımına izin vermez.

## Tek satır CAS veya parametreli koşullu SQL değişikliklerini önizleyin

Tek anahtarlı yazımlarda `preview_d1_row_change` (hem `inspect_cloud` hem `inspect_cloudflare_d1_pages` üzerinde), birincil veya tekil anahtar bazında `insert`, `update` ya da `delete` işlemini karşılaştırmalı `expected` güncel sütun değerleri ve yerel `127.0.0.1` fark ekranıyla önizler. Doğrudan Wrangler CLI’ye düşmeden veritabanı saati doğrulaması, çoklu tablo `EXISTS` koşulları veya atomik koşullu `INSERT` gerektiğinde `inspect_cloudflare_d1_pages` (`preview_d1_conditional_sql`) işlemini konumsal `sql_params`, isteğe bağlı `precondition_sql` / `postcondition_sql` ve `expected_changes_min` / `expected_changes_max` sınırlarıyla kullanın. Eşleşen `request_id` ve 64 karakterlik `sha256` ile `manage_cloudflare_d1_pages` (`apply_d1_row_change` veya `apply_d1_conditional_sql`) üzerinden uygulayın. Koşul sağlanmadığı için sıfır satır yazan sorgular sahte başarı yerine `PRECONDITION_UNMET` döndürür; yeniden denemeden önce `get_change_receipt` ve canlı satır durumunu okuyun.

## Dağıtım kanıtını ve canlı sunumu ayrı inceleyin

Onaylı Pages projesi için `list_pages_deployments`, `get_pages_deployment`, `get_pages_deployment_logs` ve `get_pages_binding_inventory` sınırlı üretim dağıtım commit özetlerini, aşama durumlarını, filtrelenmiş build günlüklerini ve bağ adlarını (asla gizli değerleri değil) verir. Kesin `deployment_id` ve `source_commit` değerlerini eşleştirin; Cloudflare dağıtım aşamasının tamamlanması özel alan adı CDN önbelleğinin veya canlı URL’nin beklenen yanıtı sunduğunu tek başına kanıtlamaz. Kamusal HTTPS adresini ayrıca doğrulayın; zaman aşımına uğramış satır yazımını veya dağıtımı körlemesine tekrarlamayın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
