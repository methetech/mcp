# GDP ile Ollama

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/ollama/ollama  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/ollama/ollama](../../en/integrations/gdp-with-ollama-ollama.md)  
> **MCP `doc_id`:** `gdp-with-ollama-ollama` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

GDP cihazınızda kurulu Ollama modellerini kullanın. Tek bir çıkarımla başlayın, ardından cihazdan hangi çıktıların paylaşılabileceğini belirleyerek toplu işleri çalıştırın ve izleyin.

---

**Yerel modeller ve toplu çıkarım** — GDP cihazınızda kurulu Ollama modellerini kullanın. Tek bir çıkarımla başlayın, ardından cihazdan hangi çıktıların paylaşılabileceğini belirleyerek toplu işleri çalıştırın ve izleyin.

## Teknik Bağlantı Özeti

- **Yön:** GDP Node → yerel Ollama
- **Kanal:** `127.0.0.1:11434`
- **Kimlik Doğrulama:** Bağlı cihazda etkin çıkarım yeteneği
- **Yerel Yetki:** Depo kapsamı, yerel politika ve çıktı paylaşım modu
- **Anahtar GDP Araçları:** `local_model`, `external_agent`
- **Ollama belgeleri:** https://docs.ollama.com/api/introduction (GDP, seçtiğiniz cihazdaki yerel Ollama hizmetine bağlanır.)

## Nasıl Çalışır?

### 1. Kullanılabilirliği kontrol edin

Seçili cihazda hizmetin durumunu ve kurulu model listesini okuyun.

### 2. Tekil çıkarımı çalıştırın

Çıkarım çalıştırmadan önce modeli tam etiketiyle seçin ve gerekirse model özetini sabitleyin.

### 3. Toplu işi başlatın ve izleyin

Onaylı girdileri gönderin, iş kimliğini saklayın ve bu kimlikle ilerlemeyi veya tamamlanan çıktıyı okuyun.

### 4. Çıktı görünürlüğünü seçin

Cihaz politikasına göre üst veri döndürün, yerel dosya yazın veya maskelenmiş uzak yanıta izin verin.

## Adım Adım Kurulum

### 1. 1. GDP cihazında Ollama’yı açın

Yerel hizmeti çalıştırın ve kullanacağınız modelin o cihazda kurulu olduğunu doğrulayın.

### 2. 2. GDP izinlerini ayarlayın

Gereken keşif veya çıkarım izinlerini etkinleştirin. Girdiye uygun bir çıktı paylaşım modu seçin.

### 3. 3. Bir modeli keşfedip deneyin

local_model ile kurulu modelleri keşfedin. Tam model etiketini seçip onaylı bir depoda küçük bir istekle başlayın.

## Örnek Başlangıç İstemleri

- **Kurulu modelleri keşfet:** "Seçili GDP cihazımda Ollama durumunu kontrol et ve kurulu modelleri tam etiketleriyle listele. Bu çalışma alanında kullanılabilen modelleri göster."
- **Toplu işi kimliğiyle kontrol et:** "Yerel çıkarım işi [iş kimliği] ilerlemesini izle. Tamamlanan ve bekleyen öğeleri bildir, yapılandırılan çıktı paylaşım modunu kullan."

## Araçlar Arası Devir (Handoff) Senaryoları

### Yerel toplu çıktıyı kod incelemesinde kullanın
- **Akış:** Ollama toplu işi → Yerel dosya → Codex
- Politika yerel dosyaya izin veriyorsa dosyanın yolunu göreve kaydedin ve aynı onaylı depoda inceleyin.

### Yerel işi ChatGPT’den kontrol edin
- **Akış:** ChatGPT → GDP iş kimliği → Ollama
- Yerel iş durumunu yetkili GDP bağlantısından inceleyin. Çıktılar cihazda yapılandırılan paylaşım moduna uyar.

## Yerel Güvenlik ve Yetki Sınırları

- Bu akış, yerel Ollama bağdaştırıcısı üzerinden kurulu modelleri kullanır. Görünürlüğü cihaz politikası ve çıktı modu belirler.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Ollama Inc. ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Yerel modeller, toplu işler ve sonuç görünürlüğü.

### Model nerede çalışır?

GDP’nin yerel Ollama hizmetine bağlandığı cihazda. Önce kurulu modelin yerel olduğunu doğrulayın.

### GDP eksik bir modeli kurabilir mi?

Modelleri cihazda Ollama’ya kurun, ardından GDP ile model etiketlerini keşfedip çıkarım çalıştırın.

### Cihazdan hangi veriler çıkabilir?

Yerel politika yalnızca üst veriye, yerel dosya çıktısına veya uzak yanıtta maskelenmiş metne izin verebilir.

### Toplu işe nasıl devam ederim?

İş kimliğini saklayın. İlerlemeyi inceleyin ve uygun kontrol noktasına sahip bir işte devam işlemini kullanın.

### Model sürümünü nasıl sabitlerim?

Kurulu model etiketini ve özetini keşfedin. Belirli bir sürüm gerektiren çıkarımı başlatırken beklenen özeti verin.
