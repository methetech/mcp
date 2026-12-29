# GDP ile WSL2

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/microsoft/wsl2  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/microsoft/wsl2](../../en/integrations/gdp-with-microsoft-wsl2.md)  
> **MCP `doc_id`:** `gdp-with-microsoft-wsl2` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Windows’ta GDP ile izinli WSL2 kontrollerini çalıştırın. Yerel kullanıcı depoyu, dağıtımı, root olmayan kullanıcıyı ve izinli işlemleri belirler.

---

**Depo kapsamlı doğrulama** — Windows’ta GDP ile izinli WSL2 kontrollerini çalıştırın. Yerel kullanıcı depoyu, dağıtımı, root olmayan kullanıcıyı ve izinli işlemleri belirler.

## Teknik Bağlantı Özeti

- **Yön:** Windows GDP Node → yerel WSL2
- **Kanal:** `host_wsl_broker_v1`
- **Kimlik Doğrulama:** Dağıtım ve root olmayan kullanıcı için depo izni
- **Yerel Yetki:** Yerel kullanıcı ve depo politikası
- **Anahtar GDP Araçları:** `gdp wsl-broker`, `submit_suggested_checks`
- **Microsoft WSL belgeleri:** https://learn.microsoft.com/en-us/windows/wsl/basic-commands (GDP kontrolleri, depo için tanımlanmış WSL2 aracı iznini kullanır.)

## Nasıl Çalışır?

### 1. Depo kapsamını doğrulayın

Onaylı Windows deposunu belirleyin ve WSL2 aracı iznini okuyun.

### 2. WSL2 hazırlığını kontrol edin

İzinli bir kontrolle dağıtımın durumunu inceleyin.

### 3. İncelenmiş kontrolü çalıştırın

İncelenmiş depo betiğini yalnızca açık izni kapsamında çalıştırın.

### 4. Sonucu doğrulayın

GDP kaydındaki yürütme arka ucunu ve çıkış kodunu doğrulayın.

## Adım Adım Kurulum

### 1. 1. Windows cihazını doğrulayın

Kurulu WSL2 dağıtımını ve root olmayan kullanıcıyı kontrol edin.

### 2. 2. Aracı iznini doğrulayın

Seçilen deponun ilgili dağıtım ve kullanıcı için izni olduğunu kontrol edin.

### 3. 3. Salt okunur kontrol çalıştırın

İzinli bir dağıtım kontrolü kullanın ve kayıtlı sonucu okuyun.

## Örnek Başlangıç İstemleri

- **WSL2 hazırlığını kontrol et:** "Seçili Windows GDP cihazında [depo] için WSL2 aracı durumuna bak. Onaylı dağıtımı ve kullanıcıyı bildir."
- **WSL2 kontrol sonucunu oku:** "GDP kontrolü [kontrol kimliği] için yürütme arka ucunu, çıkış kodunu ve gözlenen dağıtımı bildir."

## Araçlar Arası Devir (Handoff) Senaryoları

### Kontrolü depo bağlamında inceleyin
- **Akış:** WSL2 kontrolü → Onaylı depo → Codex
- Kontrol kimliğini ve kayıtlı çıktıyı aynı onaylı depoda kullanın.

### Doğrulama sonucunu özetleyin
- **Akış:** Kontrol kimliği → Doğrula → ChatGPT
- Sonucu açıklamak için kayıtlı yürütme arka ucunu ve çıkış kodunu kullanın.

## Yerel Güvenlik ve Yetki Sınırları

- Aracı, izinli ve root olmayan işlemler için açık depo izni kullanır. Dağıtım yönetimi engellenir.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Microsoft ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Windows’ta depo kapsamlı WSL2 kontrolleri.

### WSL2 izni neleri kapsar?

Onaylı bir depo, dağıtım, root olmayan kullanıcı ve izinli işlemler.

### İzni kim yönetir?

İzni Windows GDP cihazının kullanıcısı yerelde yönetir.

### Yürütme arka ucunu nasıl doğrularım?

Sonuç kaydında host_wsl_broker_v1 bilgisini ve çıkış kodunu kontrol edin.

### Hangi betikleri kullanabilirim?

Onaylı depo içinde yer alan ve izne açıkça eklenmiş incelenmiş betikleri.
