# Google Cloud Compute Engine sanal makinelerini inceleyin ve yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/google-cloud-compute-inceleme-ve-yonetim/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/inspect-and-manage-google-cloud-compute/](../../en/help/help-google-cloud-compute.md)  
> **MCP `doc_id`:** `help-google-cloud-compute` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Compute Engine filolarını, makine türlerini, diskleri ve kotaları inceleyin; SHA-256 onaylı VM veya proje değişikliklerini önizleyip sağlayıcı ve konuk etkilerini doğrulayın.

---

## Compute Engine envanterini ve maliyet sınırlarını inceleyin

Çevrimiçi bir GDP Node üzerinde onaylı Google Cloud bağlantınızla `inspect_provider_inventory` veya `inspect_cloud` (`list_instances`, `get_instance`) çağırarak Compute Engine VM filolarını, makine türlerini, bölgesel kotaları, iç içe sanallaştırma politikasını, genel imajları, diskleri, snapshot’ları ve ağları inceleyin. Çoklu `gcloud` proje keşfi, Faturalandırma, IAM, Cloud Run, Secret Manager üst verisi, Apps Script ve cihaz üstü sağlayıcılar arası sır rotasyonu için özel **Google Cloud Console ve Sır Rotasyonu** rehberine (`inspect_google_cloud` / `manage_google_cloud`) bakın. Bağlı faturalandırma Free Trial uygunluğunu, kredi bakiyesini veya sıfır kart harcamasını kanıtlamaz; onay öncesinde kota ve maliyeti ayrıca doğrulayın.

## VM veya proje altyapı değişikliklerini önizleyip yetkilendirin

VM, disk, snapshot veya ağ değişikliği öncesinde yeni bir UUID v4 `request_id` (ve isteğe bağlı `preview_ttl_seconds`, varsayılan `86400` sn / 24 saat) ile `inspect_cloud` (`preview_vm_change`, `preview_project_change`) kullanarak hedefe bağlı 64 karakterlik SHA-256 onay özeti üretin. Kesin hedefi yerel `127.0.0.1` onay ekranında inceleyin (bekleyen Cloudflare ve GCP önizlemeleri `gdp cloud review` ile birlikte onaylanabilir) ve eşleşen `request_id` ile `sha256` kullanarak `change_cloud` (`apply_vm_change`, `apply_project_change`) üzerinden uygulayın.

## Konuk ve sağlayıcı etkilerini bağımsız doğrulayın

`inspect_cloud` üzerinde `get_vm_change_receipt` veya `get_project_change_receipt` kaydını okuyun; ardından canlı örnek durumunu yeniden sorgulayın. Yapılandırılmış Compute konuk işlemleri (`run_guest_command`, `open_guest_rdp`, sınırlı dosya aktarımı) kayıtlı VM hedefine ve yerel onaya bağlıdır; RDP istemcisinin açılması veya API `200` yanıtı konuk servisin sağlıklı olduğunu tek başına kanıtlamaz. Yarıda kesilen işlemleri tekrarlamadan önce kesin `request_id` üzerinden uzlaştırın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
