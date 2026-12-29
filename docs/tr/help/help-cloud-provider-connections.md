# GDP Node üzerinde bulut sağlayıcılarını bağlayın, kalıcı kılın ve kapsamlandırın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/bulut-saglayicilarini-baglama-ve-kapsamlandirma/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/connect-and-scope-cloud-providers/](../../en/help/help-cloud-provider-connections.md)  
> **MCP `doc_id`:** `help-cloud-provider-connections` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Onaylı Cloudflare ve Google Cloud bağlantılarını inceleyin, kapsamlı OAuth veya DPAPI mühürlü kalıcı API token kaydedin; 24 saatlik önizleme TTL, toplu onay ve Güvenli Bulut Otopilotunu yönetin.

---

## Onaylı bağlantı envanterini inceleyin

`inspect_provider_inventory` kesin çevrimiçi düğümde yerelde onaylı Google Cloud bağlantılarını ve Compute Engine envanterini (en çok 100 örnek) okur; `inspect_google_cloud(operation="discover_local_gcp")` ise çoklu proje kaydı için doğrulanmış yerel `gcloud` hesaplarını ve erişilebilir GCP projelerini keşfeder. `inspect_cloud(operation="list_connections")` onaylı Google Cloud ve Cloudflare bağlantılarını ve izinli `connection_operations` işlemlerini listeler. Kimlik bilgileri cihazınızda mühürlü kalır; sohbete asla token veya gizli anahtar yapıştırmayın.

## En dar yetkili OAuth veya kalıcı yerel token kaydını seçin

`connection_operations` izin verdiğinde `change_cloud` kullanıcının yerel tarayıcısında sağlayıcı yetkilendirmesini başlatabilir/yeniden bağlayabilir, bekleyen yetkilendirmeyi iptal edebilir veya onaylı bağlantıyı kesebilir. Cloudflare OAuth kaydı (`start_cloudflare_connection` ve yeni UUID v4 `request_id`) 30 dakikalık pencere ve dar `access_mode` ön ayarları (`pages_read`, `d1_pages_full`, `workers_read`, `storage_read`, `edge_read` veya `custom_packs`) sunar. Kısa ömürlü OAuth belirteçlerinin yenileme belirteci olmadan dolduğu uzun oturumlarda `gdp cloud token-connect` ile kapsamlı Cloudflare API anahtarını yerel olarak kaydedin (DPAPI / Keychain / Secret Service mühürlü).

## Rıza, izinler ve otopilot sınırlarını doğrulayın

Kayıt sonrasında `inspect_cloud` üzerinden `effective_status`, `ready_for_api_calls`, izinli işlemleri ve yerel D1 izinlerini (`gdp cloud d1-list` / `gdp cloud d1-grant <connection_id> <database_id>`) doğrulayın. OAuth belirteci görev sırasında dolarsa ilgili bağlantıyı `change_cloud(operation="reconnect_provider")` ile yenileyin. 24 saat–7 gün `preview_ttl_seconds`, toplu `127.0.0.1` onayları (`gdp cloud approve --all-pending`) ve süreli **Güvenli Bulut Otopilotu** yetkileri için özel **Cloudflare Güvenli Otopilot ve Onaylar** rehberine bakın.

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

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
