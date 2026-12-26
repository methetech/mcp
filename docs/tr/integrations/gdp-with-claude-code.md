# Claude Code ile GDP — Terminal Koordinasyonu ve Doğrulama

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/anthropic/claude-code  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/anthropic/claude-code](../../en/integrations/gdp-with-claude-code.md)  
> **MCP `doc_id`:** `gdp-with-claude-code` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Claude Code terminal iş akışlarını GDP Desktop yerel politikası, çoklu ajan koordinasyonu, kanıt doğrulaması ve diğer araçlara kesintisiz devirle güçlendirin.

---

**Yerel Ajan · Yönetilen MCP** — Claude Code’un terminal hızını koruyun; üzerine ortak süreklilik, çoklu ajan kapsam koruması ve her depoda doğrulanabilir kanıt ekleyin.

## Teknik Bağlantı Özeti

- **Yön:** Çift Yönlü · Gelen MCP + Giden external_agent
- **Kanal:** `https://mcp.methe.tech/gdp/mcp ↔ GDP Desktop`
- **Kimlik Doğrulama:** OAuth 2.1 (MCP) + Yerel Oturum Politikası (external_agent)
- **Yerel Yetki:** Açık depo kapsamı, engellenen komutlar ve Git yayın kapısı
- **Anahtar GDP Araçları:** `external_agent`, `inspect_workspace_coordination`, `checkpoint_context`, `prove_patch`, `verify_operation`

## Nasıl Çalışır?

### 1. Dosya Çakışması Koruması

Claude Code kardeş oturumların dokunduğu dosyalara girmeden önce aktif çalışma alanı taleplerini ve kroniği kontrol edin.

### 2. Bağlam Sıkıştırma ve Limit Dayanıklılığı

Doğrulanmış ilerlemeyi GDP checkpoint’lerine kaydedin; bağlam sıfırlamaları veya kota sınırları mühendislik kararlarınızı silmesin.

### 3. Uzaktan Güvenli Yönlendirme

ChatGPT, Claude veya Antigravity’den external_agent üzerinden sınırlı bir yerel Claude Code oturumu başlatın ve izleyin.

### 4. Doğrulanmış Teslim Kapısı

Uygulamayı Git yayınından ayırın: push öncesinde farkları ve gerçek komut çıkışlarını GDP Desktop’ta doğrulayın.

## Adım Adım Kurulum

### 1. Deponuzu GDP Desktop’ta hazırlayın

Depoyu GDP Desktop Inspect’te açıp onaylayın ve izin verilen/engellenen komut kurallarınızı gözden geçirin.

### 2. Claude Code’a GDP MCP sunucusunu ekleyin

Barındırılan GDP MCP uç noktasını Claude Code MCP yapılandırmanıza ekleyin ve tarayıcı OAuth yetkilendirmesini tamamlayın.

```text
claude mcp add --transport http gdp https://mcp.methe.tech/gdp/mcp
```

### 3. inspect_task_context ile koordine edin

Kapsamlı terminal görevlerine canlı GDP görev, şerit ve çalışma alanı koordinasyon durumunu okuyarak başlayın.

## Örnek Başlangıç İstemleri

- **Düzenleme öncesi durum kontrolü:** "Bu depo için inspect_task_context ve inspect_workspace_coordination çağır; düzenlemeye başlamadan önce aktif paralel işleri özetle."
- **Doğrulanmış işi devret:** "Kontrollerimizi çalıştır, oluşan farkı doğrula ve GDP Desktop’tan inceleyip yayımlayabilmemiz için bir GDP checkpoint’i kaydet."

## Araçlar Arası Devir (Handoff) Senaryoları

### Claude Code → Claude (Derin İnceleme)
- **Akış:** Claude Code testleri koşar → GDP Kanıt Fişi → Claude mimariyi denetler
- Doğrulanmış test kanıtlarını ve checkpoint’leri üst düzey mimari inceleme için Claude’a aktarın.

### Claude Code → Gemini (Geniş Bağlam Kontrolü)
- **Akış:** Claude Code düzenler → checkpoint_context → Gemini çapraz depo etkisini tarar
- Yeniden düzenlenen dalın checkpoint’ini geniş dokümantasyon ve çapraz depo etkilerini taraması için Gemini’a devredin.

## Yerel Güvenlik ve Yetki Sınırları

- GDP, Claude Code kurmaz ve Anthropic API/abonelik anahtarlarınızı saklamaz.
- Yerel engellenen komut kuralları ve Acil Durdurma her uzak komuta önceliklidir.
- Gerçek yerel doğrulama olmadan hiçbir oturum turu kanıt olarak kabul edilmez.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Anthropic ile bağlantılı değildir.

## Sıkça Sorulan Sorular

Claude Code’u GDP MCP’ye bağlama, external_agent koordinasyonu, çakışma önleme ve bağlam sıkıştırması sonrası checkpoint koruma hakkında sorular.

### GDP’nin yönetilen MCP sunucusunu Claude Code’a nasıl eklerim?

https://mcp.methe.tech/gdp/mcp adresini Claude Code içinde HTTP MCP sunucusu olarak kaydedin (örneğin claude mcp add --transport http gdp https://mcp.methe.tech/gdp/mcp) ve tarayıcıda OAuth oturumunu tamamlayın.

### Claude Code’un zaten yerel terminal erişimi varken neden GDP ile kullanmalıyım?

GDP, Claude Code’a sağlayıcılar arası kalıcı Task/Lane checkpoint’leri, çoklu ajan çakışma koruması, GDP Web üzerinden uzaktan görünürlük, Patch Doctor geri alma kayıtları ve ayrı Git yayın kapısı kazandırır.

### ChatGPT veya Claude web üzerinden yerel bir Claude Code görevi başlatabilir miyim?

Evet. external_agent etkinse ve Windows düğümünüzde Claude Code kurulu ve uygunsa, uzak bir yapay zeka yerel politikanız altında sınırlı bir Claude Code oturumu oluşturup izleyebilir.

### Claude Code bağlam sıkıştırmasına girdiğinde GDP nasıl yardımcı olur?

Sıkıştırma öncesinde veya büyük aşamalarda yapısal bir GDP checkpoint’i kaydedin. Ardından inspect_continuity ve resume_context geçmişi uydurmadan hedefi, kısıtları, doğrulanmış değişiklikleri ve sonraki adımı geri getirir.

### GDP, Claude Code ile Antigravity’nin aynı dosyayı eşzamanlı düzenlemesini nasıl önler?

Her iki ajan da ortak dosyaları düzenlemeden önce inspect_workspace_coordination ve inspect_workspace_chronicle ile aktif kapsam taleplerini ve son olayları görebilir.

### GDP, Claude Code test koşumlarının kanıtını kaydeder mi?

Evet. GDP üzerinden yürütülen veya doğrulanan kontroller düz metin beyanı yerine gözlemlenebilir işlem ve kanıt kayıtları üretir.

### Bir özelliğin ortasında Claude Code’dan Codex’e geçebilir miyim?

Evet. Doğrulanmış dal durumunu GDP’ye checkpoint olarak kaydedin; aynı depoda Codex’i açıp keşfi baştan yapmadan aynı şeritten devam edin.

### external_agent üzerinden çalışan Claude Code oturumlarında engellenen komut listem geçerli midir?

Evet. Yerel GDP Desktop engellenen komut kuralları, onaylı depo sınırları ve Acil Durdurma koordine edilen her external_agent oturumunda uygulanır.

### Claude Code ile çalışırken GDP tüm depomu buluta yükler mi?

Hayır. Claude Code makinenizde yerel çalışır; GDP yalnızca koordinasyon ve süreklilik için gereken sınırlı üstveriyi, checkpoint’leri ve istenen MCP verilerini eşzamanlar.

### Claude Code’un değiştirdiği dosyalardan yalnızca seçtiklerimi nasıl yayımlarım?

GDP Desktop Inspect’te çalışma ağacını inceleyin ve seçici Git yayınıyla yalnızca göndermek istediğiniz doğrulanmış yolları commit ve push edin.
