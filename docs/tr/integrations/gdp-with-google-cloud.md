# GDP ile Google Cloud

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/cloud  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/cloud](../../en/integrations/gdp-with-google-cloud.md)  
> **MCP `doc_id`:** `gdp-with-google-cloud` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Çok projeli Google Cloud bağlantılarını keşfedin; Faturalandırma, etkin API’ler, ETag korumalı IAM, Compute Engine VM’leri, Cloud Run, Secret Manager üst verisi, OAuth markaları ve Apps Script projelerini inceleyin; gizli değerleri MCP’ye taşımadan cihaz üstü sır rotasyonu yapın.

---

**Projeler, IAM, Compute, Cloud Run ve Sırlar** — Çok projeli Google Cloud bağlantılarını keşfedin; Faturalandırma, etkin API’ler, ETag korumalı IAM, Compute Engine VM’leri, Cloud Run, Secret Manager üst verisi, OAuth markaları ve Apps Script projelerini inceleyin; gizli değerleri MCP’ye taşımadan cihaz üstü sır rotasyonu yapın.

## Teknik Bağlantı Özeti

- **Yön:** GDP Node → Google Cloud
- **Kanal:** `GDP Node · Google Cloud API`
- **Kimlik Doğrulama:** Kapsamı sınırlı Google bağlantısı
- **Yerel Yetki:** Cihaz ve proje politikası · değişikliğe özel onay
- **Anahtar GDP Araçları:** `inspect_google_cloud`, `manage_google_cloud`, `inspect_cloud`, `change_cloud`
- **Google Cloud belgeleri:** https://docs.cloud.google.com/compute/docs/overview (Bu akışı kendi kaynağınızda denemek için aşağıdaki GDP kurulumundan başlayın.)

## Nasıl Çalışır?

### 1. Projeyi inceleyin

Bağlı projeyi, erişilebilen kaynak envanterini ve Google’ın bildirdiği faturalandırma bağlantısını kontrol edin.

### 2. Sanal makineyi kontrol edin

Bölgeyi ve durumu okuyun. Yeni sanal makine planlarken makine türlerini, imajı ve kotayı inceleyin.

### 3. Değişikliği önizleyin

Belirli bir sanal makineyi oluşturmayı, başlatmayı veya durdurmayı önizleyin. Uygulamadan önce isteği inceleyip yerel onay alın.

### 4. Sonucu doğrulayın

Değişiklik kaydını okuyun ve oluşan durumu doğrulamak için Compute Engine’i tekrar sorgulayın.

## Adım Adım Kurulum

### 1. 1. Bulut bağlantısını seçin

İncelemek istediğiniz proje için onaylı Google Cloud bağlantısı bulunan çevrimiçi GDP Node’u seçin.

### 2. 2. Kaynağı belirleyin

Doğrulanmış yerel gcloud hesaplarını keşfedin veya onaylı bir proje bağlantısı seçin; kesin proje kimliğini, IAM rol/üyesini, servisi veya VM bölgesini doğrulayın.

### 3. 3. İlk incelemeyi çalıştırın

Önizleme hazırlamadan önce canlı proje durumunu doğrulamak için discover_local_gcp veya get_project_billing / list_enabled_services / list_instances çalıştırın.

## Örnek Başlangıç İstemleri

- **Proje envanterini çıkar:** "Onaylı GDP Node üzerinde [proje] için Compute Engine sanal makinelerini listele. Ad, bölge ve güncel durumu göster. Değişiklik yapma."
- **VM başlatmayı önizle:** "[bağlantı] üzerinden [bölge] içindeki [sanal makine] başlatma işlemini önizle. Tam hedefi ve onay için kullanılacak kaydı göster, sonra dur."

## Araçlar Arası Devir (Handoff) Senaryoları

### Bakım sonrası herkese açık siteyi inceleyin
- **Akış:** VM durumu → Aynı URL → Performans
- VM üzerinde çalışan bir web hizmeti varsa sanal makineyi doğruladıktan sonra herkese açık adresin performansını ayrıca ölçün.

### Altyapı bulgularını devredin
- **Akış:** Bulut incelemesi → GDP kontrol noktası → Codex
- Bir yapılandırma veya depo değişikliği gerekiyorsa doğrulanan sanal makineyi ve işlem kaydı kimliğini göreve ekleyin.

## Yerel Güvenlik ve Yetki Sınırları

- Seçili GDP Node üzerindeki onaylı Google Cloud bağlantısı, erişilebilecek projeyi ve işlemleri sınırlar.
- Tam değişikliği yerelde gözden geçirin. Kaynak oluşturmadan önce kotayı ve faturalandırmayı ayrıca kontrol edin.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

GDP’de Google Cloud bağlantıları, VM değişiklikleri ve doğrulama.

### Hangi bağlantıyı kullanmalıyım?

Hedef proje için çevrimiçi GDP Node üzerindeki onaylı Google Cloud bağlantısını seçin.

### Sanal makineleri değiştirmeden inceleyebilir miyim?

Evet. Onaylı bağlantıyla sanal makineleri listeleyip bildirilen bölgeyi ve durumu okuyun.

### Hangi VM değişikliklerini önizleyebilirim?

GDP’nin Compute Engine akışı sanal makine oluşturma, başlatma ve durdurma önizlemelerini destekler.

### Faturalandırma bağlantısı VM maliyetini gösterir mi?

İnceleme projenin faturalandırma bağlantısını gösterir. Seçilen makine ve bölge için güncel maliyeti, kredileri ve kotaları ayrıca kontrol edin.

### VM değişikliğini nasıl doğrularım?

Değişiklik kaydını okuyun ve Compute Engine’de aynı sanal makineyi yeniden sorgulayın.
