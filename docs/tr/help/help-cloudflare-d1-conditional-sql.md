# Koşullu ve atomik Cloudflare D1 SQL değişiklikleri çalıştırın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/kosullu-d1-sql-degisiklikleri/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/conditional-d1-sql-mutations/](../../en/help/help-cloudflare-d1-conditional-sql.md)  
> **MCP `doc_id`:** `help-cloudflare-d1-conditional-sql` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Veritabanı saati korumaları, çoklu tablo EXISTS kontrolleri, uygulama anı önkoşulları ve sıfır satır korumasıyla parametreli tek ifadeli D1 INSERT, UPDATE ve DELETE sorgularını önizleyip uygulayın.

---

## Korumalı ve parametreli tek bir DML ifadesi tasarlayın

Tek anahtarlı karşılaştırmalı yazma (`preview_d1_row_change`) yeterli olmadığında—örneğin atomik `INSERT … SELECT WHERE NOT EXISTS`, veritabanı saatiyle süre/kira doğrulaması (`datetime('now')` / `unixepoch()`) veya çoklu tablo koşul kontrollerinde—ham Wrangler CLI SQL’e düşmek yerine `inspect_cloudflare_d1_pages(operation="preview_d1_conditional_sql")` ve `manage_cloudflare_d1_pages(operation="apply_d1_conditional_sql")` kullanın.

Her önizleme, yerel olarak izin verilmiş bir D1 `database_id` üzerinde tam olarak **tek bir** parametreli DML ifadesi (`INSERT`, `UPDATE`, `DELETE` veya `sql_params` konumsal `?` bağlamalı `WITH … DML`) kabul eder. Çok ifadeli betikler, DDL (`CREATE`/`ALTER`/`DROP`), `PRAGMA`, `ATTACH` ve sistem tablosu yazımları fail-closed biçimde reddedilir.

## Önkoşulları, satır sınırlarını ve otomatik Time Travel yer imini önizleyin

Yeni bir UUID v4 `request_id` (ve isteğe bağlı `preview_ttl_seconds`, varsayılan `86400` sn / 24 saat) ile birlikte şu korumaları tanımlayın:

- **`precondition_sql` / `precondition_params`**: Hem önizleme anında hem de yazma hemen başlamadan önce (just-in-time) değerlendirilen salt okunur `SELECT`; süresi geçmiş onayların değişmiş duruma yazmasını engeller.
- **`postcondition_sql` / `postcondition_params`**: Yazmadan hemen sonra çalıştırılıp makbuza işlenen bağımsız doğrulama sorgusu.
- **`expected_changes_min` / `expected_changes_max`**: Etkilenen satır alt/üst sınırları (varsayılan alt sınır `1`); koşulu tutmadığı için sıfır satır yazan bir sorgunun sessiz başarı sayılmasını önler.

Veriyi değiştirmeden önce GDP otomatik olarak değişiklik öncesi D1 **Time Travel yer imini** kaydeder ve yerel `127.0.0.1` incelemesi (`gdp cloud review` / `gdp cloud approve`) için hedefe bağlı 64 karakterlik SHA-256 özeti döndürür.

## Sonucu doğrulayın ve PRECONDITION_UNMET durumunu temiz yönetin

Eşleşen `request_id` ve `sha256` ile `manage_cloudflare_d1_pages(operation="apply_d1_conditional_sql")` çağrısını yapın ve ardından `get_change_receipt` kaydını okuyun. Uygulama anı önkoşulu sağlanmazsa veya etkilenen satır sayısı `expected_changes_min` değerinin altında kalırsa (örneğin dolmuş bir zaman penceresi veya başka bir işlemce alınmış kayıt), GDP sonucu sahte başarı yerine açıkça **`PRECONDITION_UNMET`** olarak sınıflandırır. Belirsiz veya zaman aşımına uğramış bir yazımı körlemesine tekrarlamayın; önce `get_change_receipt` ile güncel `query_d1_readonly` satırlarını inceleyin ve gerekirse kaydedilen Time Travel yer iminden geri dönün.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
