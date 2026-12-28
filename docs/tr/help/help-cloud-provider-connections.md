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

Kullanıcı tarayıcı yetkilendirmesini bitirdikten sonra `inspect_cloud` üzerinden get_provider_connection_status ve Cloudflare kaydı için get_cloudflare_enrollment_status kullanın. request_id’yi yalnızca aynı kesin niyette yeniden kullanın; bağlantı kimliğini, hedef proje/hesabı, `effective_status`, `ready_for_api_calls`, izinli işlemleri ve yerel D1 veritabanı izinlerini (`gdp cloud d1-list` / `gdp cloud d1-grant <connection_id> <database_id>`) doğrulayın. Yetki eksikse veya `token_expired` bildiriliyorsa tahmin yürütmek yerine ilgili bağlantı için `change_cloud(operation="reconnect_provider")` ile yeniden bağlanın. Bulut değişikliği için türlendirilmiş önizlemeyi ve kesin onay SHA-256 değerini inceleyin, yerelde `gdp cloud review` veya `gdp cloud approve` ile onay verin ve yalnızca eşleşen niyeti uygulayın; karşılık gelen kaydı okuyun. Bu akış, barındırılan Google Web/Commerce yetkilendirmesi ve Azure VM yürütmesinden ayrıdır.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Windows’ta Cloudflare ve Google Cloud kimlik bilgileri cihazınızda DPAPI korumalı olarak kalır; bekleyen üretim özetlerini `gdp cloud review` veya `gdp cloud pending` ile onaylayın.
- Çevrimiçi düğüm durumunu ve bağlı yüzeyleri GDP Desktop **Ana Sayfa** veya **GDP Web**’den doğrulayın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS Apple Silicon’da tarayıcı OAuth kaydı ve yerel `gdp cloud review` onayları, sohbete belirteç yapıştırmadan Keychain destekli yerel GDP Node üzerinde çalışır.
- Bağlı cihaz durumunu ve etkinlik makbuzlarını **GDP Web**’de inceleyin.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux `x86_64` üzerinde sağlayıcı belirteçlerini düğümde tutarken SSH veya yerel terminallerden `gdp cloud pending`, `gdp cloud review --no-browser` ve `gdp cloud d1-grant` kullanın.
- Düğüm erişilebilirliğini ve değişiklik makbuzlarını **GDP Web**’de doğrulayın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
