# GDP Node üzerinde bulut sağlayıcılarını bağlayın ve kapsamlandırın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/bulut-saglayicilarini-baglama-ve-kapsamlandirma/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/connect-and-scope-cloud-providers/](../../en/help/help-cloud-provider-connections.md)  
> **MCP `doc_id`:** `help-cloud-provider-connections` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Yerelde onaylanmış sağlayıcı envanterini inceleyin, kullanıcının tarayıcısında kesin izinleri yetkilendirin ve bulut değişikliği öncesi bağlantı durumunu uzlaştırın.

---

## Onaylı bağlantı envanterini inceleyin

`inspect_provider_inventory` kesin çevrimiçi düğümde yerelde onaylı Google Cloud bağlantılarını ve Compute Engine envanterini okur; instance sonuçları 100 ile sınırlıdır. list_connections ile `inspect_cloud` yerelde onaylı Google Cloud ve Cloudflare bağlantılarını, kullanılabilir connection_operations işlemlerini kapsar. Düğüm kapsamındaki bu işlemler tahmini depo değil açık düğüm kimliği gerektirir. Kimlik bilgileri cihazda kalır; sohbete token yapıştırmak gerekmez.

## En dar yetkili kayıt akışını seçin

connection_operations izin veriyorsa `change_cloud` kullanıcının yerel tarayıcısında sağlayıcı yetkilendirmesini başlatabilir/yeniden bağlayabilir, bekleyen yetkilendirmeyi iptal edebilir veya onaylı bağlantıyı kesebilir. Cloudflare kaydı start_cloudflare_connection ve yeni UUID v4 request_id kullanır. En dar access_mode’u seçin: örneğin pages_read, d1_pages_full, workers_read, storage_read, edge_read veya açık capability_packs ile custom_packs. Her görev için geniş read_write ya da platform_full gerekmez. Yükseltme veya yenileme isteği kullanıcı onayı değildir; kapsam sessizce genişletilmemelidir.

## Onayı, hedefi ve etkin kapsamı doğrulayın

Kullanıcı tarayıcı yetkilendirmesini bitirdikten sonra `inspect_cloud` üzerinden get_provider_connection_status ve Cloudflare kaydı için get_cloudflare_enrollment_status kullanın. request_id’yi yalnızca aynı kesin niyette yeniden kullanın; bağlantı kimliğini, hedef proje/hesabı, izinli işlemleri ve yerel politikayı doğrulayın. Yetki eksik veya süresi dolmuşsa durup uzlaştırın. Bulut değişikliği için türlendirilmiş önizlemeyi ve kesin onay SHA-256 değerini inceleyin, yerel onay alın ve yalnızca eşleşen niyeti uygulayın; karşılık gelen kaydı okuyun. Bu akış, barındırılan Google Web/Commerce yetkilendirmesi ve Azure VM yürütmesinden ayrıdır.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
