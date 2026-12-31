# Google ile web performansı ve ölçüm denetimi

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/google-web-olcum-ve-analiz/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/audit-google-web-measurement/](../../en/help/help-google-web-measurement.md)  
> **MCP `doc_id`:** `help-google-web-measurement` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

PageSpeed, CrUX, Search Console, GA4 ve Tag Manager verilerini (duraklatılmış etiketleri ayıran GTM tetiklenme kırılımıyla) okuyun; sitemap veya etiket değişikliklerini önizleyin.

---

## Hesabı ve mülkleri seçin

Hesaba özel etkin katalogda `inspect_google_web` ve `manage_google_web` araçlarını keşfedin. Önce `connection_status` (`dedicated_google_oauth_env` ve etkin yetenek paketleri dahil) durumunu kontrol edin; gerekirse `manage_google_web` üzerindeki `start_connect` ile mülklere erişimi olan Google hesabında yalnızca gereken artımlı izinleri yetkilendirin. PageSpeed Insights ve CrUX, Google OAuth olmadan genel URL/origin ölçümlerini destekler; Search Console, GA4 ve GTM için yetkilendirilmiş kaynak gerekir. Rakamları karşılaştırmadan önce kesin site, mülk, container ve çalışma alanı kimliklerini doğrulayın.

## Sınırlı ölçüm denetimi çalıştırın

Birleşik URL denetimi için `audit_url_full`; odaklı tanılamalar için `pagespeed_crux`, `gsc_query_analytics`, `gsc_inspect_url`, `gsc_list_sitemaps`, `ga4_run_report`, `ga4_realtime`, `gtm_inspect` ve `audit_gtm_health` kullanın. `audit_gtm_health` çıktısındaki `tag_firing_breakdown`, bilinçli olarak duraklatılmış GTM etiketlerini GA4 gerçek zamanlı akışta gerçekten eksik kalan etkin etiketlerden ayırarak yanlış eksik-etkinlik uyarılarını önler. Dönem, cihaz stratejisi ve URL/origin kapsamını açıkça karşılaştırın. Laboratuvar PageSpeed ve saha CrUX verileri farklı katmanları ölçer; saha verisinin bulunmaması sıfır puan değildir.

## Değişiklikleri önizleyip yalnızca onaylı kapsamı uygulayın

`preview_web_change`, sitemap gönderimi, GTM çalışma alanı değişikliği veya sürüm yayını için yazmasız SHA-256 bağlı plan oluşturur. Yükü, kesin hedefi ve istenen harici etkiyi inceleyin. Ancak bundan sonra eşleşen `approval_sha256` ve tekilleştirme için idempotency anahtarıyla `apply_gsc_submit_sitemap`, `apply_gtm_workspace_change` veya `apply_gtm_publish_version` kullanın. Canlı GTM sürümü yayını ayrıca `confirm_live_js_publish=true` gerektirir; açık yayın isteği olmadan kullanmayın. Gerçek tetiklenmeyi doğrulamak için güncel sitemap, çalışma alanı/sürüm durumunu ve GA4 gerçek zamanlı verisini okuyun. Çoklu hesap OAuth izolasyonu, 403/404 kardeş hesap yönlendirmesi ve 512 KB yanıt sıkıştırması dahil uçtan uca mimari anlatım için [Google Search Console, GA4, GTM ve Merchant Center MCP rehberimize](https://methe.tech/blogum/google-search-console-ga4-gtm-mcp-rehberi/) göz atın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
