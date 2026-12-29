# Cloudflare D1 ve Pages’i inceleyin ve yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/cloudflare-d1-ve-pages-yonetimi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-cloudflare-d1-and-pages/](../../en/help/help-cloudflare-d1-pages.md)  
> **MCP `doc_id`:** `help-cloudflare-d1-pages` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Pages projelerini ve D1 şemalarını denetleyin, toplu salt okunur SQL çalıştırın; migrasyonları, koşullu D1 SQL yazımlarını, yerel gizli değişkenleri ve Pages dağıtımlarını önizleyip uygulayın.

---

## Bağlantıyı seçin ve altyapıyı denetleyin

Çevrimiçi GDP Node’da yerelde onaylı Cloudflare Platform bağlantısıyla `inspect_cloudflare_d1_pages` ve `manage_cloudflare_d1_pages` araçlarını kullanın (tek etkin bağlantı okumalarda otomatik seçilir). `audit_project_stack` ile kesin Pages `project_name` ve isteğe bağlı D1 `database_id` belirterek proje ayarlarını, son dağıtımları, özel alan adlarını, D1 envanterini, şemayı, migrasyon defterini ve Time Travel yer imini tek çağrıda inceleyin; dağıtım günlüklerini `list_pages_deployments`, `get_pages_deployment` ve `get_pages_deployment_logs` ile okuyun.

`query_d1_readonly` ile parametreli tek bir `SELECT` / `WITH … SELECT` (`sql` + `bind_values`) çalıştırabilir veya `queries` dizisiyle 1 ila 4 salt okunur sorguyu tek turda toplu yürütebilirsiniz. Yazma, DDL, `PRAGMA` ve sistem tabloları reddedilir; gizli değişkenlerin yalnızca adları döner. Yerel D1 izinlerini `gdp cloud d1-list` / `gdp cloud d1-grant <connection_id> <database_id>` ile yönetin.

## Veritabanı, binding veya dağıtım değişikliğini önizleyin

Yeni bir UUID v4 `request_id` (ve isteğe bağlı `preview_ttl_seconds`, varsayılan `86400` sn / 24 saat) ile `inspect_cloudflare_d1_pages` üzerinde özet-bağlı plan üretin: `preview_d1_create_database`, `preview_d1_apply_migrations` (mevcut Wrangler `(id, name, applied_at)` defterlerini bozmadan korur), `preview_d1_restore_bookmark`, `preview_d1_row_change`, `preview_d1_conditional_sql` (veritabanı saati korumaları ve önkoşullar için özel **Koşullu D1 SQL Değişiklikleri** rehberine bakın), `preview_pages_create_project`, `preview_pages_update_bindings` (`delete_env_vars` ve yalnızca yerel `local_secret_var_names`), `preview_pages_trigger_deployment`, `preview_pages_rollback_deployment` veya `preview_pages_add_domain`.

`local_secret_var_names` içindeki gizli değerler asla sohbete veya MCP’ye yazılmaz; yalnızca yerel `127.0.0.1` onay ekranında toplanır (veya `manage_google_cloud` ile cihaz üstünde döndürülür), DPAPI ile mühürlenip uygulama anında doğrudan Cloudflare’e iletilir ve yerelden hemen silinir. Eşleşen `request_id` ve `sha256` ile `manage_cloudflare_d1_pages` üzerinden yerelde onaylayarak veya geri alınabilir gizli olmayan işlemler için etkin **Güvenli Bulut Otopilotu** yetkisiyle uygulayın.

## Etkiyi doğrulayın ve güvenle kurtarın

Aynı `request_id` için `get_change_receipt` kaydını okuyun; ardından canlı şemayı, satır durumunu, Time Travel yer imini veya hizmet veren Pages URL’sini bağımsız doğrulayın. Yarıda kesilen D1 migrasyonlarında `get_change_receipt(reconcile=true)` kullanarak SQL’i tekrar çalıştırmadan defteri, şema sayımlarını ve yer imini uzlaştırın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
