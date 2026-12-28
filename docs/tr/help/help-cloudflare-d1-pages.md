# Cloudflare D1 ve Pages’i inceleyin ve yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/cloudflare-d1-ve-pages-yonetimi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-cloudflare-d1-and-pages/](../../en/help/help-cloudflare-d1-pages.md)  
> **MCP `doc_id`:** `help-cloudflare-d1-pages` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Pages projenizi ve D1 veritabanınızı denetleyin, şema ve migrasyon durumunu inceleyin, ardından sınırlı değişiklikleri önizleyip onaylayın.

---

## Bağlantıyı seçin ve altyapıyı denetleyin

Çevrimiçi GDP Node’da `inspect_cloudflare_d1_pages` ve `manage_cloudflare_d1_pages` araçlarını keşfedin. Yalnızca yerelde onaylanmış Cloudflare Platform bağlantısını kullanın; kesin `node_id` ve bağlantı kimliğini belirtin (tek etkin bağlantı normal okumalarda otomatik seçilebilir). `audit_project_stack` ile kesin Pages projesini ve isteğe bağlı D1 veritabanı kimliğini seçin. Proje yapılandırmasını, özel alan adlarını, D1 envanterini, şemayı, migrasyon defterini ve Time Travel yer imini inceleyin.

`query_d1_readonly` tek SELECT veya WITH … SELECT sorgusunu, toplulaştırmalar dahil, destekler. Yazma, DDL, PRAGMA ve sistem tabloları reddedilir. Gizli bağların yalnızca adları görülebilir; değerleri gösterilmez. Bir veritabanı için açık yerel D1 izni gerekiyorsa `gdp cloud d1-list` ile durumu kontrol edip `gdp cloud d1-grant <connection_id> <database_id>` çalıştırın; süresi dolan OAuth oturumu için bildirilen `connection_id` ile `change_cloud` (`reconnect_provider`) akışını başlatın.

## Veritabanı veya dağıtım değişikliğini önizleyin

İnceleme aracındaki uygun `preview_*` işlemini kullanın: veritabanı oluşturma, depo sınırındaki sıralı SQL migrasyonları, Time Travel geri yükleme, Pages projesi oluşturma, bağ güncelleme, dağıtım tetikleme/geri alma veya alan adı ekleme. Yeni bir UUID v4 `request_id` ve açık bağlantı seçin. Ortamı, kesin hedefi, SQL dosyalarını veya bağ değişikliklerini ve SHA-256 değerini inceleyin. Wrangler ile oluşturulmuş ve `d1_migrations` tablosu `sha256` sütunu olmadan `(id, name, applied_at)` kullanan mevcut D1 veritabanlarında önizleme mevcut geçmişi bozmadan eski defter şemasını (`wrangler_legacy_no_sha256`) algılayıp korur ve `checksum_verification_supported: false` bilgisini açıkça raporlar; uyumsuz özel tablolar önizlemede güvenli biçimde reddedilir. Rastgele SQL yazımıyla sınırı aşmayın; erişim anahtarlarını sohbete koymayın.

İstenen etki için kesin SHA-256 özetini yerelde `gdp cloud review` (yerel onay arayüzü) veya `gdp cloud pending` / `gdp cloud approve <request_id> --sha256 <hash>` ile onaylayın, ardından aynı istek kimliği ve SHA-256 ile `manage_cloudflare_d1_pages` üzerindeki uygun uygulama işlemini çağırın. Üretim ve yıkıcı işlemler yerelde açık hash onayı gerektirir; önizleme sağlayıcıyı değiştirmez. Dağıtım ve geri alma gerçek harici etkilerdir, yalnızca Git yaması değildir.

## Etkiyi doğrulayın ve güvenle kurtarın

Aynı istek için `get_change_receipt` sonucunu ve güncel şema, migrasyon defteri, yer imi veya dağıtım/yapılandırma kanıtını okuyun. Kesilmiş ya da uygulanmış fakat doğrulanmamış migrasyonda SQL’i tekrar çalıştırmadan defter, şema sayımları ve yer imini uzlaştırın. Zaman aşımına uğrayan migrasyonu körlemesine tekrarlamayın. Erişim veya sağlayıcı durumu belirsizse önizlemede kalıp eksik kanıtı belirtin.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
