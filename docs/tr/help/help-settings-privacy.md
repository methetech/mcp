# Gizlilik ve güvenlik ayarları referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ayarlar-gizlilik-ve-guvenlik/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/settings-privacy-and-security/](../../en/help/help-settings-privacy.md)  
> **MCP `doc_id`:** `help-settings-privacy` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-26

GDP Desktop’taki tüm gizlilik ve onay ayarları: dışa giden içerik sansürleme, özel gizli terimler ve Yerel Yapay Zekâ yanıt sınırlarının yerel cihazda nasıl sabitlendiğini öğrenin.

---

## Dışa giden bağlam gizlilik filtresini yapılandırın

Depo parçaları, günlükler veya tanılama verileri bir yapay zekâ istemcisine ya da bulut aktarımına gitmeden önce GDP dışa giden maskeleme uygular:

- **`privacy_context_mode`** — *Dışa Giden Bağlam Gizlilik Filtresi* (`Local Security Policy · Pinned`, varsayılan: `Practical`). Seçenekler:
  - `Strict (Mask Sensitive Identifiers)`: Hassas tanımlayıcıları, yerel dosya yollarını, belirteçleri ve sır biçimli değerleri en katı düzeyde maskeler.
  - `Practical (Recommended)`: Güvenilir yama üretimi için kod yapısını korurken gizli değerleri, yetki başlıklarını, özel anahtarları ve yerel yolları maskeler.
  - `Off (Raw Context)`: Maskelenmemiş çalışma alanı metni gönderir (yalnızca yerel açık tercihle; yol çitindeki hassas dosya yasakları yine geçerlidir).
- **Özel gizli terimler:** **Ayarlar → Gizlilik (Settings → Privacy)** ekranında yerleşik algılayıcılara ek olarak projeye özgü anahtar sözcükleri, şirket içi alan adlarını veya müşteri kodlarını yerel listeye ekleyebilirsiniz; GDP bunları dışa giden bağlamdan otomatik sansürler.

## Bulut araç onayını ve gelen yama alımını yönetin

Üç temel ayar, uzak web oturumlarının yerel güvenliği zayıflatmasına izin vermeden bulut tetikli komutlar ve gelen yama gönderimleri için onay eşiğini belirler:

- **`gateway_approval_policy`** — *Bulut Araç Yürütme Onay Politikası* (`Local Security Policy · Pinned`, varsayılan: `Balanced`). Seçenekler: `Strict (Always Confirm)`, `Balanced (Recommended)`, `Low Friction (Trusted Only)`. GDP Web Ayarları üzerinden uzaktan zayıflatılamaz.
- **`confirm_terminal_command`** — *Doğrulama komutlarını çalıştırmadan önce onayla* (`Local Policy · Persistent`, varsayılan: `On`). Hedef depoda etkin bir Otomatik Çalıştırma (Auto-Run) izni yoksa terminal doğrulama adımları öncesinde açık onay ister.
- **`allow_patch_submit`** — *İnceleme kuyruğuna gelen yama gönderimlerine izin ver* (`Local Security Policy · Pinned`, varsayılan: `On`). Bağlı MCP istemcilerinin İncele kuyruğunuza yama taslağı göndermesini sağlar. İzinsiz depolarda diskteki hiçbir dosya değişmeden önce küresel `confirm_incoming_apply` kuralı geçerlidir.

> `allow_patch_submit` seçeneğini kapattığınızda bağlı GDP Desktop salt okunur inceleme moduna geçer: yapay zekâ istemcileri onaylı depo bağlamını okuyabilir, ancak tüm gelen yama gönderimleri girişte reddedilir.

## Yerel Yapay Zekâ veri aktarım tavanını belirleyin

`local_model` üzerinden yerel Ollama modellerini çalıştırırken yerel çıktının ne kadarının uzak MCP istemcisine dönebileceğini bu ayar belirler:

- **`local_inference.data_transfer_mode`** — *Yerel Yapay Zekâ Veri Aktarım Tavanı* (`Local Policy · Persistent`, varsayılan: `Remote Response`). Seçenekler:
  - `Metadata Only (Hashes & Metrics)`: Yalnızca SHA-256 özetlerini, belirteç sayılarını, süreleri ve tamamlanma durumunu döndürür; üretilen hiçbir metin cihazınızdan çıkmaz.
  - `Local Artifact (Repo File Only)`: Üretilen çıktıyı depo içindeki yol çitiyle doğrulanmış bir dosyaya yazar ve uzaktaki istemciye yalnızca dosya üst verisini iletir.
  - `Remote Response (Privacy Masked)`: Maskelenmiş metni uzak çağırana döndürmeden önce etkin `privacy_context_mode` sansür filtresini uygular.

> **Yüzey:** `desktop` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-26
