# Google Cloud Console projeleri, IAM, Apps Script ve cihaz üstü sır rotasyonu

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/google-cloud-console-ve-sir-rotasyonu/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/google-cloud-console-and-secret-rotation/](../../en/help/help-google-cloud-console-and-secrets.md)  
> **MCP `doc_id`:** `help-google-cloud-console-and-secrets` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Yerel gcloud projelerini keşfedin; Faturalandırma, API’ler, IAM, Cloud Run, Secret Manager üst verisi, OAuth markaları ve Apps Script’i inceleyin; ortak sırları GCP, Cloudflare ve Apps Script arasında cihaz üstünde döndürün.

---

## Yerel gcloud projelerini keşfedin ve Console durumunu inceleyin

Çevrimiçi bir GDP Node üzerinde `inspect_google_cloud`, yerel `gcloud` kimlik bilgilerini MCP’ye veya yapay zekâ bağlamına hiç açmadan çoklu proje görünürlüğü sağlar:

- **`discover_local_gcp`**: Doğrulanmış yerel `gcloud` hesaplarını ve erişilebilir GCP projelerini listeler; böylece tek bir bağlantıya sıkışmadan birden fazla GCP projesini kontrollü biçimde kaydedebilirsiniz.
- **Proje ve Console incelemesi**: `get_project_billing`, `list_enabled_services`, `get_project_iam_policy`, `list_service_accounts`, `list_cloud_run_services`, `list_secret_metadata` (yalnızca sır adları ve sürüm üst verisi; gizli içerik asla dönülmez), `inspect_oauth_brands` ve `inspect_apps_script_project` işlemlerini çalıştırın.

Bağlı faturalandırma bilgisi Free Trial uygunluğunu, kalan krediyi veya sıfır kart harcamasını kanıtlamaz; ücretli API’leri etkinleştirmeden önce faturalandırma durumunu ayrıca doğrulayın.

## IAM, API, proje kaydı ve Apps Script değişikliklerini önizleyip uygulayın

Her mutasyon, yeni bir UUID v4 `request_id`, 64 karakterlik SHA-256 özeti ve ayarlanabilir onay ömrüyle (`preview_ttl_seconds`, varsayılan `86400` sn / 24 saat) iki aşamalı önizleme (`inspect_google_cloud`) ve uygulama (`manage_google_cloud`) akışını izler:

- **`preview_enroll_gcp_project` → `apply_enroll_gcp_project`**: Yerel `gcloud` hesabındaki ek bir projeyi kapsamlı GDP bağlantısı olarak kaydeder.
- **`preview_enable_api_service` / `preview_disable_api_service`**: Belirtilen GCP API servislerini makbuz kaydıyla açar veya kapatır.
- **`preview_update_project_iam_binding`**: İyimser eşzamanlılık `etag` korumasıyla kesin bir IAM rol/üye bağını ekler veya kaldırır.
- **`preview_create_secret_container` ve `preview_apps_script_update_files`**: Yerel `127.0.0.1` onayı sonrasında Secret Manager kapsayıcısı oluşturur veya Google Apps Script dosyalarını günceller.

Google’ın yalnızca tarayıcıdan izin verdiği ekranlarda (örneğin bulut tarayıcıların HTTP 403 aldığı OAuth marka doğrulaması veya istemci oluşturma adımlarında) `manage_google_cloud(operation="open_console_deep_link")` ile izinli Google Cloud Console sayfasını doğrudan yerel masaüstü tarayıcınızda açabilirsiniz.

## Ortak sırları MCP’ye taşımadan cihaz üstünde döndürün

Ortak bir gizli anahtarın **GCP Secret Manager** (`gcp_secret_target`), **Cloudflare Pages** (`cloudflare_pages_target`) ve **Google Apps Script** (`apps_script_target`) arasında eşzamanlı güncellenmesi gerektiğinde `inspect_google_cloud(operation="preview_rotate_shared_secret")` ve `manage_google_cloud(operation="apply_rotate_shared_secret")` kullanın. Yerel onay sonrasında (bekleyen Cloudflare + GCP önizlemeleri tek `127.0.0.1` ekranında birlikte onaylanabilir) GDP Node, yeni CSPRNG değerini (veya yerel operatör girdisini) doğrudan cihaz üzerinde üretir, her onaylı sağlayıcı hedefine yazar ve geriye yalnızca sürüm kimlikleriyle doğrulama özetlerini döndürür; düz metin sırlar asla sohbete, MCP paketlerine veya model günlüklerine girmez. Ardından `get_change_receipt` ve güncel üst veri okumalarıyla tüm hedefleri doğrulayın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
