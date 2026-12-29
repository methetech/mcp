# GDP ile Azure Virtual Machines

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/microsoft/azure-vms  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/microsoft/azure-vms](../../en/integrations/gdp-with-microsoft-azure-vms.md)  
> **MCP `doc_id`:** `gdp-with-microsoft-azure-vms` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Kayıtlı Azure VM’lerini GDP’de inceleyin. İşlem planını gözden geçirin, kullanıcı onayı alın ve seçilen hedefteki sonucu doğrulayın.

---

**Onaylı VM işlemleri** — Kayıtlı Azure VM’lerini GDP’de inceleyin. İşlem planını gözden geçirin, kullanıcı onayı alın ve seçilen hedefteki sonucu doğrulayın.

## Teknik Bağlantı Özeti

- **Yön:** GDP Node → kayıtlı Azure VM
- **Kanal:** `Azure Managed Run Command`
- **Kimlik Doğrulama:** Kayıtlı Azure bağlantısı ve hedef izinleri
- **Yerel Yetki:** İzinli hedef ve kullanıcı onayı
- **Anahtar GDP Araçları:** `manage_azure_vms`
- **Azure Run Command belgeleri:** https://learn.microsoft.com/en-us/azure/virtual-machines/run-command-overview (GDP, onaylı işlemler için Azure Managed Run Command kullanır.)

## Nasıl Çalışır?

### 1. Hedefi inceleyin

Kayıtlı VM bilgilerini okuyun ve ilgili hedefi doğrulayın.

### 2. Riskleri inceleyin

Plandaki hedef listesini ve risk değerlendirmesini kontrol edin.

### 3. Onayı doğrulayın

Onayın önerilen işlem ve hedefle eşleştiğini doğrulayın.

### 4. Yürütme sonucunu okuyun

Yürütme kimliğiyle sonucu ve varsa çıktıyı kontrol edin.

## Adım Adım Kurulum

### 1. 1. Bağlantıyı doğrulayın

Azure aboneliğini ve kayıtlı bağlantıyı doğrulayın.

### 2. 2. Kayıtlı bir VM seçin

Yetkili hedefleri listeleyin ve ilgili VM’yi inceleyin.

### 3. 3. Planı gözden geçirin

Önerilen işlemi kontrol edin ve yürütmeden önce kullanıcı onayını alın.

## Örnek Başlangıç İstemleri

- **Kayıtlı Azure VM’lerini listele:** "Bu GDP oturumunun erişebildiği kayıtlı Azure VM hedeflerini listele. Hedef kimliklerini ve platformlarını bildir. Değişiklik yapma."
- **Yürütme kaydını oku:** "Azure yürütmesi [yürütme kimliği] için hedefi, gözlenen durumu ve varsa çıktıyı bildir."

## Araçlar Arası Devir (Handoff) Senaryoları

### VM işlemini inceleyin
- **Akış:** Yürütme kimliği → Doğrula → ChatGPT
- Kayıtlı sonucu incelemek için yetkili oturumda yürütme kimliğini kullanın.

### Sonucu yerel kodla karşılaştırın
- **Akış:** Doğrulanan sonuç → Onaylı depo → Codex
- Doğrulanan hedefi ve sonucu onaylı depodaki oturuma aktarın.

## Yerel Güvenlik ve Yetki Sınırları

- Yürütme için yetkili hedef ve kullanıcı onayı gerekir. Ajan onay isteyebilir.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Microsoft ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Azure VM hedefleri, onaylar ve yürütme kayıtları.

### Hangi VM’leri inceleyebilirim?

Yetkili Azure bağlantısına kayıtlı ve geçerli GDP oturumunda görülebilen hedefleri.

### Yürütmeyi kim onaylar?

Belirli işlemi kullanıcı onaylar. Ajan onay isteyebilir.

### Yürütmeyi nasıl doğrularım?

Yürütme kimliğiyle kayıtlı hedefi, durumu ve varsa çıktıyı okuyun.

### Sonuç hâlâ belirsizse ne yapmalıyım?

Yeniden denemeden önce mevcut yürütme kaydını kontrol edip sonucunu netleştirin.
