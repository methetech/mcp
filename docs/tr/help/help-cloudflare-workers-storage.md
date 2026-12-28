# Cloudflare Workers, KV ve R2’yi inceleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/cloudflare-workers-ve-depolama-yonetimi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-cloudflare-workers-and-storage/](../../en/help/help-cloudflare-workers-storage.md)  
> **MCP `doc_id`:** `help-cloudflare-workers-storage` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Sunucusuz hizmetleri ve depolamayı denetleyin; sürüm, rota, namespace, anahtar ve bucket değişikliklerini uygulamadan önce önizleyin.

---

## Önce çalışma zamanını ve envanteri inceleyin

Onaylı Cloudflare bağlantısı olan kesin çevrimiçi GDP Node’da `inspect_cloudflare_workers_storage` kullanın. `audit_runtime_overview` Workers, R2 bucket’ları ve KV namespace’lerini birleştirir; isteğe bağlı olarak belirli Worker ve rotaları inceleyin. Bildirilen kapsamda Worker metaverisini, KV anahtarlarını ve R2 nesne listelerini okuyun. Nesnenin listelenmesi içeriğinin kanıtı veya değiştirme izni değildir.

## Sınırlı değişikliği önizleyip onaylayın

Önizlemeler Worker sürümü yükleme/etkinleştirme, rota oluşturma veya güncelleme, KV namespace oluşturma, KV değer yazma/silme ve R2 bucket oluşturmayı kapsar. Açık bağlantı ve yeni UUID v4 istek kimliği kullanın. Worker yüklemesinde depo sınırındaki paket ve beklenen dosya SHA-256 değeri; KV yazımında kesin UTF-8 değerinin hash’i kullanılır. Önizlemeyi ve hedef ortamı inceleyin. `manage_cloudflare_workers_storage` ile yalnızca istenen değişikliği, eşleşen istek kimliği ve SHA-256 ile uygulayın. Üretim veya yıkıcı işlemler yerel hash onayı gerektirir. Sürüm yüklemek etkinleştirmek değildir.

## Çalışma zamanı ve depolamayı ayrı doğrulayın

`get_change_receipt` sonucunu ve güncel Worker metaverisi/rotalarını, namespace anahtarlarını veya bucket envanterini okuyun. Başarılı yükleme canlı trafiğin yeni sürümü kullandığını kanıtlamaz; etkinleştirmeyi ayrıca doğrulayın. Zaman aşımı yazımın başarısız olduğunun kanıtı değildir. Yeniden denemeden önce isteği uzlaştırın. Kimlik bilgilerine, sınırsız depolama yazımına veya listelenmeyen işlemlere izin verilmiş sayılmaz.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
