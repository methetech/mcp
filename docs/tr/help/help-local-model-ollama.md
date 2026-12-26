# Ollama ve local_model ile yerel yapay zekâ modellerini kullanın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ollama-ile-yerel-modelleri-kullanmak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/use-local-llms-with-ollama/](../../en/help/help-local-model-ollama.md)  
> **MCP `doc_id`:** `help-local-model-ollama` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-26

GDP’nin local.inference.v1 aracısı ile bulut veya IDE ajanlarını kurulu Ollama modellerinize SHA-256 özet kilidi, ortak GPU sınırı ve veri aktarım tavanıyla güvenle bağlayın.

---

## Yerel geri dönüşe sabitlenmiş Ollama mimarisini anlayın

GDP’nin `local_model` MCP aracı, güvenilir yerel yetenek `local.inference.v1` üzerine kuruludur. Windows PSEC / AppContainer izolasyonunu gevşetmeden ve keyfi bir HTTP vekil sunucusu açmadan bulut ya da IDE ajanlarının kendi ekran kartınızdaki kurulu modelleri kullanmasını sağlar:

- **Yalnızca incelenmiş yerel hedef:** Etkin sağlayıcı bağdaştırıcısı `ollama` olup yalnızca `127.0.0.1:11434` adresine sabitlenmiştir ve HTTP yönlendirmelerini (`3xx`) koşulsuz reddeder. İstek içinde `url`, `base_url`, `host`, `port`, `proxy` veya özel `headers` alanı gönderilmesi doğrudan engellenir.
- **Yıkıcı model yaşam döngüsü işlemleri yoktur:** `local_model` asla model indirmez, silmez, kopyalamaz ve Ollama sistem servisini başlatıp durdurmaz. Modelleri yerel olarak siz kurarsınız (`ollama pull <model>`), GDP ise yalnızca keşif ve çıkarım yapar.
- **Güvenilmeyen model çıktısı sınırı:** Doğrudan tekil çıkarım ve toplu işler yerel model çıktısını yalnızca veri olarak ele alır; modelin ürettiği hiçbir araç çağrısını veya kabuk komutunu yürütmez. Çok turlu yerel Ollama ajan oturumları `external_agent` altında ayrı bir izinle denetlenir.

> `local.inference.v1` mimarisi gelecek sürümlerde ek yerel çıkarım motorları için genişletilebilir bağdaştırıcı sözleşmesi kullanır; şu an aktif olarak desteklenen sağlayıcı `127.0.0.1:11434` üzerindeki `ollama` servisidir.

## Yerel Yapay Zekâ izinlerini ve GPU sınırlarını ayarlayın

**Ayarlar → Otomasyon (Settings → Automation)** ekranında Yerel Yapay Zekâ / Çıkarım Aracısı bölümüne inin (tüm kontroller `Local Policy · Persistent` kapsamındadır ve GDP Web’den uzaktan yükseltilemez):

1. **`local_inference.enabled`** seçeneğinin **Açık** olduğunu doğrulayın (kapatıldığında Hold My Beer açık olsa bile tüm yerel çıkarım anında durur).
2. **`local_inference.permission_mode`** modunu seçin:
   - **`Inherit GDP Policy (HMB)` (varsayılan):** Onaylı depolarda Hold My Beer politikasını izler.
   - **`Discovery Only`:** Uzak çağrıları yalnızca salt okunur `health`, `discover` ve `inspect_model` işlemleriyle sınırlar.
   - **`Explicit Scope Toggles`:** Yalnızca aşağıda tek tek açtığınız izinleri (`allow_discovery`, `allow_inference`, `allow_batch`, `allow_agent_session`) etkinleştirir.
3. Ekran kartı belleğinin (VRAM) taşmaması için tekil çıkarım, toplu işler ve Ollama ajan oturumları arasında ortak sınır olarak **`local_inference.max_concurrency`** (`1`–`4`, varsayılan `1`) değerini ayarlayın.
4. Bir çağrı bittikten sonra modelin ekran kartı belleğinde en fazla ne kadar kalabileceğini belirlemek için **`local_inference.max_keep_alive_seconds`** (`0`–`3600`, varsayılan `300`) tavanını seçin.

## Tekil çıkarım, toplu işler ve veri aktarım tavanını yönetin

`local_model`, onaylı bir `repo_id` kapsamına bağlı on bir standart eylem sunar:

- **Envanter ve sağlık:** `health`, `discover` ve `inspect_model` (model üst verisini ve kesin SHA-256 özetini döndürür; model etiketi değiştiyse koşulsuz durması için çıkarım veya toplu iş çağrılarına `expected_digest` ekleyebilirsiniz).
- **Çalıştırma ve izleme:** `infer` (`64` mesaja ve `256000` girdi karakterine kadar tek turlu sohbet; `temperature`, `top_p`, `seed`, `num_ctx`, `num_predict` gibi sıkı doğrulanan parametreler), `batch_submit` (`200` satır içi veya `20000` bildirim öğesine kadar kontrol noktalı toplu iş), `batch_resume`, `observe`, `await` (çağrı başına en fazla 60 saniye bekleme), `read_result`, `cancel` (anında iptal) ve `list_jobs`.
- **Veri aktarım tavanı (`Ayarlar → Gizlilik → local_inference.data_transfer_mode`):** `Metadata Only` (makinenizden hiçbir metin çıkmaz; yalnızca özetler ve ölçütler döner), `Local Artifact` (çıktıyı yol çitiyle doğrulanmış depo içi bir dosyaya yazar ve uzaktan yalnızca üst veri döndürür) veya `Remote Response` (maskelenmiş metni döndürmeden önce etkin `privacy_context_mode` filtresini uygular) seçeneklerinden birini belirleyin.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-26
