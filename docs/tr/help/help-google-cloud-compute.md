# Google Cloud Compute ve proje kaynaklarını inceleyin ve yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/google-cloud-compute-inceleme-ve-yonetim/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/inspect-and-manage-google-cloud-compute/](../../en/help/help-google-cloud-compute.md)  
> **MCP `doc_id`:** `help-google-cloud-compute` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

VM kaynaklarını, kotayı, faturalandırma bağlantısını ve imajları okuyun; kesin Compute veya proje değişikliklerini önizleyip maliyet varsayımı olmadan kayıtları doğrulayın.

---

## Kesin Google Cloud projesini ve politikayı inceleyin

Yerelde onaylı Google Cloud bağlantısı bulunan çevrimiçi düğümde list_instances ve get_instance için `inspect_provider_inventory` veya `inspect_cloud` kullanın. Makine türleri, bölgesel kotalar, iç içe sanallaştırma politikası, hizmet durumu, faturalandırma bağlantısı, desteklenen genel imaj çözümleme ve kaynak listelerini (disk, snapshot, ağ ve subnet) inceleyin. Kesin zone, VM ve kaynak kimliklerini seçin. Faturalandırma bağlantısı Free Trial uygunluğunu, kredi bakiyesini veya karttan sıfır harcamayı kanıtlamaz; değişiklik onayından önce maliyet ve kota ayrıca kontrol edilmelidir.

## Compute veya proje değişikliğini önizleyip yetkilendirin

create_instance, start_instance veya stop_instance için preview_vm_change kullanın. Oluşturma kesin genel imaj adını (yalnızca family değil), makine türünü, subnet ve disk boyutunu gerektirir; tedarik modelini ve maliyeti inceleyin. Tanımlı hizmet/organizasyon politikası, disk, snapshot, ağ ve silme işlemleri ya da sınırlandırılmış yapılandırılmış konuk işlemleri için preview_project_change kullanın. Bunlar güvenlik veya maliyet açısından önemli sonuçları olabilen harici etkilerdir, Git işlemleri değildir.

Yerel onaydan sonra `change_cloud` ile eşleşen apply_vm_change veya apply_project_change ve kesin önizleme SHA-256 değerini kullanın. Aynı niyet için aynı istek kimliğini koruyun. Faturalandırma bağlantısından veya başarılı önizlemeden onay çıkarımı yapmayın.

## Sağlayıcı ve konuk etkilerini bağımsız doğrulayın

get_vm_change_receipt veya get_project_change_receipt ve ardından güncel kaynak durumunu okuyun. Yapılandırılan konuk işlemleri, kesin kayıtlı hedefe ve yerel onaya bağlı sınırlı run_guest_command, open_guest_rdp ve küçük konuk dosyası yükleme/indirmeyi kapsar; RDP istemcisi açılması etkileşimli bağlantı kanıtı değildir. Sağlayıcı kabulünü konuk betiği veya hizmet başarısı saymayın. Belirsiz sonuçları uzlaştırın, çözülmemiş değişikliği tekrar etmeyin.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
