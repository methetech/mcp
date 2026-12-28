# GDP Araçları: BULUT VE ALTYAPI KÖPRÜLERİ (4 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-cloud.md)  
> **MCP `doc_id`:** `gdp-tools-cloud` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

BULUT VE ALTYAPI KÖPRÜLERİ grubundaki 4 GDP aracı: inspect_cloud, change_cloud, inspect_provider_inventory, manage_azure_vms.

---

GDP Tool Atlas grubu **BULUT VE ALTYAPI KÖPRÜLERİ** kapsamındaki **4 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## inspect_cloud

Çevrimiçi bir GDP düğümündeki yerel onaylı Google Cloud veya Cloudflare bağlantılarını, D1 şemalarını, sınırlı satır sorgularını ve VM/proje değişiklik önizlemelerini okur.

- **Politika Sınırı:** Yerel bağlantı iznine bağlı salt okunur bulut incelemesidir; D1 sorguları en fazla 50 satırla sınırlıdır, anahtarlar cihazınızdan çıkmaz.
- **Girdiler:** İsteğe bağlı: action (list_connections, get_provider_connection_status, query_d1_rows, preview_vm_change, preview_project_change), connection_id, columns, change, command.
- **Çıktılar:** Onaylı bağlantı durumları, sınırlı D1 şema/satırları veya bulut değişiklikleri için SHA-256 onay önizleme özetleri.
- **İş Akışı Rolü:** Canlı Cloudflare D1 veya GCP altyapısını inceler ve değişiklik öncesi kesin SHA-256 onay özeti çıkarır.
- **Kullanım rehberi:** GDP Node üzerinde bulut sağlayıcılarını bağlayın ve kapsamlandırın (`help-cloud-provider-connections`)
- **Kullanım rehberi:** Google Cloud Compute ve proje kaynaklarını inceleyin ve yönetin (`help-google-cloud-compute`)
- **Kullanım rehberi:** Cloudflare D1 satırlarını ve Pages dağıtım tanılamasını inceleyin (`help-cloudflare-rows-and-deployment-diagnostics`)

## change_cloud

Yerel onaylı bulut OAuth bağlantılarını başlatır/kapatır veya SHA-256 onaylı Google Cloud VM ve proje değişikliklerini iletir.

- **Politika Sınırı:** Öncesinde inspect_cloud önizlemesi ve kesin SHA-256 eşleşen yerel kullanıcı onayı gerektirir; bulut yazımına kendi yetki vermez.
- **Girdiler:** İsteğe bağlı: action, connection_id, authorization_request_id, access_mode, change, command.
- **Çıktılar:** OAuth bağlantı durumu veya uzlaştırma için kalıcı bulut değişiklik alındı kimliği.
- **İş Akışı Rolü:** İnsan onaylı ve denetlenebilir bulut altyapı değişikliklerini kalıcı alındı takibiyle yürütür.
- **Kullanım rehberi:** GDP Node üzerinde bulut sağlayıcılarını bağlayın ve kapsamlandırın (`help-cloud-provider-connections`)
- **Kullanım rehberi:** Google Cloud Compute ve proje kaynaklarını inceleyin ve yönetin (`help-google-cloud-compute`)
- **Kullanım rehberi:** Cloudflare D1 satırlarını ve Pages dağıtım tanılamasını inceleyin (`help-cloudflare-rows-and-deployment-diagnostics`)

## inspect_provider_inventory

Belirtilen çevrimiçi GDP düğümündeki onaylı Google Cloud bağlantılarını ve en fazla 100 Compute Engine VM örneğinin durumunu okur.

- **Politika Sınırı:** Çalışma alanı gerektirmeyen salt okunur envanter okumasıdır; bağlantı izinleri yereldir ve kimlik bilgileri cihazdan çıkmaz.
- **Girdiler:** İsteğe bağlı: node_id, connection_id, operation, zone, instance.
- **Çıktılar:** En fazla 100 Compute Engine örneği, bölge ve canlı durum üst verisinden oluşan envanter.
- **İş Akışı Rolü:** Canlı GCP sunucu filosu sağlığını ve örnek envanterini doğrudan yapay zeka istemcisinden denetler.
- **Kullanım rehberi:** GDP Node üzerinde bulut sağlayıcılarını bağlayın ve kapsamlandırın (`help-cloud-provider-connections`)
- **Kullanım rehberi:** Google Cloud Compute ve proje kaynaklarını inceleyin ve yönetin (`help-google-cloud-compute`)

## manage_azure_vms

İzin listeli Azure VM envanteri, R0-R5 risk planlaması, onay talebi, Managed Run Command çalıştırma ve uzlaştırma için birleşik Azure köprüsü.

- **Politika Sınırı:** İzin listeli hedefler ve insan onay referansı gerektirir; grant_approval işlemi ajan MCP çağrılarında kesin olarak reddedilir (HTTP 403).
- **Girdiler:** Zorunlu: action (list_connections, list_targets, inspect_target, plan_execution, request_approval, submit_execution, reconcile_execution, get_execution_output vb.). İsteğe bağlı: approval_ref, command_profile, description, actor.
- **Çıktılar:** VM envanteri, R0-R5 ön risk planı, onay talebi kaydı, çalıştırma alındısı veya komut çıktısı.
- **İş Akışı Rolü:** Yerel Git depolarındaki planla → onayla → çalıştır → uzlaştır disiplinini canlı Azure VM filolarına taşır.
- **Kullanım rehberi:** Azure VM yürütmesini planlayın ve doğrulayın (`help-azure-vm-execution`)
