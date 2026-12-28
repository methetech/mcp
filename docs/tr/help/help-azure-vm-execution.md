# Azure VM yürütmesini planlayın ve doğrulayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/yetkili-azure-sanal-makineleri-yonetme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-authorized-azure-vms/](../../en/help/help-azure-vm-execution.md)  
> **MCP `doc_id`:** `help-azure-vm-execution` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

İzinli sanal makineleri keşfedin, komutları planlayın, gerektiğinde insan onayı alın ve yürütme kayıtlarını uzlaştırın.

---

## Yetkilendirilmiş Azure hedefini keşfedin

Kullanılabilir olduğunda `manage_azure_vms`, işlem türüne göre ayrılan sözleşmeyle Azure Execution Bridge’i sunar. `list_connections`, `list_targets` ve `inspect_target` ile kesin bağlantıyı, aboneliği, kaynak grubunu, işletim sistemini ve mantıksal VM hedefini doğrulayın. Bağlı yürütme için çevrimiçi GDP cihazı ve uygun Azure izinleri gerekir. Bağlantı/hedef kaydetmek ayrı bir değişikliktir; aboneliğe sınırsız erişim vermez.

## Komutu planlayın ve insan onayı isteyin

Sınırlı betik/komut ve risk sınıfı (R0–R5) için `plan_execution` kullanın. Hedefi, konuk kullanıcıyı, komut profilini, zaman aşımını ve beklenen kanıt işaretlerini kontrol edin. Onay gerekiyorsa `request_approval` ile insan operatörü bekleyin; `grant_approval` yalnızca insana açıktır, ajanlara reddedilir. R2+ çalıştırmalarda gereken `approval_ref` ve benzersiz idempotency anahtarını kullanın. Plan veya onay talebi VM’de çalıştırma değildir.

## Gerçek sonucu yürütün ve uzlaştırın

Onaylı hedef için `submit_execution`, açıkça yetkili filo için `execute_on_targets` kullanın; yürütmeden önce paralellik ve hata stratejisini (canary veya sıralı gruplar dahil) inceleyin. Kesin yürütme kimlikleri ve beklenen işaretler için `get_execution` ve sayfalı `get_execution_output` okuyun. Belirsiz sonuçta `retry_execution` düşünmeden önce `reconcile_execution` kullanın. Kuyrukta olmak veya başarılı istek, istenen konuk sistem etkisini kanıtlamaz. Gerçek VM durumunu doğrulayın; hedefi genişletmeyin ve tamamlanmış olabilecek değişikliği otomatik tekrarlamayın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
