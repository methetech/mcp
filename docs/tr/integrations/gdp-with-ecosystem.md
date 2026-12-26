# GDP ile AI Ekosistemi — OpenAI, Anthropic ve Google İçin Ortak Kontrol Düzlemi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with](../../en/integrations/gdp-with-ecosystem.md)  
> **MCP `doc_id`:** `gdp-with-ecosystem` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Görevi bir sağlayıcıda başlatın, doğrulanmış bağlamı GDP üzerinden taşıyın ve yerel yetkiyi buluta devretmeden diğer sağlayıcıda kaldığınız yerden devam edin.

---

Görevi bir sağlayıcıda başlatın, doğrulanmış bağlamı GDP üzerinden taşıyın ve yerel yetkiyi buluta devretmeden diğer sağlayıcıda kaldığınız yerden devam edin.

## Sağlayıcılar Arası Birleşik İş Devri (Unified Relay)

1. **OpenAI (ChatGPT · Codex)** — *Kapsam ve ilk yama*: Depoyu inceler ve checkpoint kaydeder (`checkpoint_context`)
2. **Anthropic (Claude · Claude Code)** — *Denetim ve test koşumu*: Aynı şeridi devralır ve farkı doğrular (`resume_context + prove_patch`)
3. **Google (Gemini · Antigravity)** — *Geniş analiz ve teslim*: İşi tamamlar; Git onayı Desktop’ta kalır (`verify_operation`)

> Bağlam GDP üzerinden OpenAI, Anthropic ve Google arasında taşınır; yerel yazma ve Git yayın yetkisi her zaman GDP Desktop’ta kalır.

## Desteklenen Sağlayıcılar ve İstemciler

- **OpenAI** (`gdp-with-openai`): ChatGPT’nin erişimini Codex’in yerel hızıyla birleştirin; tek GDP Desktop politikası, doğrulanmış farklar ve diğer yapay zekalara kesintisiz devirle çalışın. — https://mcp.methe.tech/gdp/ile/openai
- **Anthropic** (`gdp-with-anthropic`): Claude’un mimari derinliğini Claude Code’un terminal hızıyla birleştirin; yerel kanıt, açık onay sınırları ve sağlayıcılar arası taşınabilirlikle kontrolü koruyun. — https://mcp.methe.tech/gdp/ile/anthropic
- **Google** (`gdp-with-google`): Gemini iş akışlarını ve Antigravity IDE/CLI oturumlarını yerel depolarınıza bağlayın; doğrulanmış kanıt, çoklu düğüm yönlendirmesi ve OpenAI/Anthropic’e açık devirle çalışın. — https://mcp.methe.tech/gdp/ile/google

- **ChatGPT** (Resmî Eklenti · Yönetilen MCP, `gdp-with-chatgpt`): Canlı ChatGPT eklentisi veya özel MCP ile bağlanıp depoları inceleyin, doğrulanmış yamalar hazırlayın ve görev devredin. — https://mcp.methe.tech/gdp/ile/openai/chatgpt
- **Codex** (Yerel Ajan · Yönetilen MCP, `gdp-with-codex`): Codex’i GDP MCP’ye bağlayın veya yerel Codex oturumlarını Patch Doctor ve kanıt akışıyla GDP Desktop’tan koordine edin. — https://mcp.methe.tech/gdp/ile/openai/codex
- **Claude** (Yönetilen MCP Bağlayıcısı, `gdp-with-claude`): Claude web, Cowork veya Claude Desktop’ı uzak MCP ile bağlayıp yerel kodu inceleyin, yamaları gözden geçirin ve kanıtları doğrulayın. — https://mcp.methe.tech/gdp/ile/anthropic/claude
- **Claude Code** (Yerel Ajan · Yönetilen MCP, `gdp-with-claude-code`): Terminaldeki Claude Code oturumlarını GDP sürekliliği, çalışma alanı koruması, kanıt kayıtları ve yerel external_agent kontrolüne bağlayın. — https://mcp.methe.tech/gdp/ile/anthropic/claude-code
- **Gemini** (Yönetilen MCP · Gemini CLI, `gdp-with-gemini`): Gemini ve Gemini CLI’ı GDP dosya paketleri, kanıt kontrolleri, düğüm yönlendirmesi ve Antigravity/Codex devirleriyle eşleştirin. — https://mcp.methe.tech/gdp/ile/google/gemini
- **Antigravity** (Doğal IDE/CLI · Yönetilen MCP, `gdp-with-antigravity`): Antigravity IDE ve CLI oturumlarını GDP sürekliliği, çoklu düğüm yönlendirmesi, kanıt kapıları ve oturum devirleriyle koordine edin. — https://mcp.methe.tech/gdp/ile/google/antigravity

## Sıkça Sorulan Sorular

GDP’nin birden fazla yapay zeka sağlayıcısını nasıl bağladığı, Task ve Lane sürekliliğini nasıl koruduğu, çift yönlü yerel ajan koordinasyonu ve yerel makine yetkisi hakkında sık sorulan sorular.

### GDP neden yalnızca "istemciler" yerine "GDP İle" ifadesini kullanıyor?

Çünkü GDP çift yönlü çalışır. ChatGPT, Claude ve Gemini gibi uzak ortamlar MCP üzerinden GDP’ye bağlanırken; GDP Desktop da yerel politikanız altında external_agent aracılığıyla Codex, Antigravity, Claude Code, Gemini CLI ve OpenCode gibi yerel kodlama ajanlarını keşfedip koordine edebilir.

### ChatGPT’de başlattığım bir göreve Codex, Claude veya Antigravity’de devam edebilir miyim?

Evet. GDP kapsamlı işleri Task, Lane ve Segment yapısında izler. checkpoint_context ile yapısal bir checkpoint (hedef, kısıtlar, kararlar, değişen dosya yolları ve sonraki adım) kaydettiğinizde, aynı hesaba ve çalışma alanına yetkili başka bir yapay zeka discover_contexts ve resume_context ile aynı şeritten devam edebilir.

### Kaydedilmiş bir GDP checkpoint’i başka bir yapay zekaya otomatik yazma yetkisi verir mi?

Hayır. Kaydedilen bağlam yalnızca bilgi ve kanıt referanslarını taşır; sessiz yürütme yetkisi devretmez. Yeni bir yapay zeka dosya düzenlemeden veya komut çalıştırmadan önce GDP hedef cihazı, onaylı depoyu, aktif dalı ve yerel GDP Desktop politikanızı yeniden doğrular.

### Me the Tech üzerinden model token’ı satın almam gerekir mi?

Hayır. Mevcut OpenAI, Anthropic ve Google abonelikleriniz sıfır token komisyonuyla sizde kalır. GDP Cloud planları yalnızca yönetilen MCP Geçidi kapasitesini, kayıtlı bilgisayar sayısını, eşzamanlı aktif işleri ve kuyruk önceliğini belirler.

### Hesap açmadan GDP’yi ücretsiz kullanabilir miyim?

Evet. GDP Free ($0/ay), Me the Tech hesabı olmadan GDP Desktop üzerinde yerel depo inceleme, Patch Doctor ve yerel politika kontrolü sunar. Hesaba bağlı erişim ise uzak MCP geçidi sürekliliğini, çoklu cihaz yönlendirmesini ve bulut kapasite katmanlarını açar.

### Tüm desteklenen sağlayıcılar için ortak MCP uç noktası hangisidir?

Tüm yönetilen MCP bağlantıları tek ortak HTTPS uç noktasını kullanır: https://mcp.methe.tech/gdp/mcp. Kimlik doğrulama tarayıcıda OAuth 2.1 ile yapılır; üçüncü taraf sohbetlere sabit makine anahtarı yapıştırmanız gerekmez.

### Birden fazla yapay zeka ajanı aynı depoda birbirinin işini ezmeden çalışabilir mi?

GDP; çalışma alanı koordinasyonu, dosya kapsam görünürlüğü ve kronik kayıtlarını (inspect_workspace_coordination, inspect_workspace_chronicle) Patch Doctor ön-görüntü kontrolleriyle birlikte sunar. Böylece paralel veya ardışık ajanlar aktif işleri görür ve commitlenmemiş emeği korumaya yardımcı olur.

### GDP ileride yerel LLM modellerini de destekleyecek mi?

Evet; yerel ve egemen model devamlılığı GDP mimari yol haritasının bir parçasıdır. Task, Lane, checkpoint ve politika kuralları tek bir bulut sağlayıcısının sohbet geçmişinde değil GDP’de tutulduğu için aynı kontrol düzlemi kendi barındırdığınız yerel modellere devir yapabilecek şekilde tasarlandı.

### GDP Desktop hangi işletim sistemlerinde çalışır?

GDP Desktop şu anda Windows 10 (derleme 19041+) ve Windows 11 için imzalı Microsoft Store MSIX paketi olarak dağıtılır. Yetkili Windows GDP Desktop düğümünüz çevrimiçi olduğu sürece macOS, Linux, iOS, Android veya tarayıcıdaki ChatGPT ya da Claude üzerinden uzaktan bağlanabilirsiniz.

### GDP bir yapay zekanın sessizce commit veya push atmasını nasıl engeller?

GDP; depo okuma, yama hazırlama, yerel doğrulama kontrolleri ve Git yayınını birbirinden ayrı aşamalar olarak yönetir. Bir yama testlerden geçse bile Git commit ve push, GDP Desktop yerel yetkisi altında ayrı bir onay adımı olarak kalır.

### Bir yapay zeka işin ortasında kota sınırına veya bağlam sıkıştırmasına takılırsa ne olur?

İlerlemeyi kaybetmek veya neyin bittiğini tahmin etmek yerine GDP dayanıklı işlem kayıtları ve checkpoint’ler tutar. inspect_operation veya verify_operation ile gerçek sonucu doğrulayıp sonraki adıma yeni bir oturumda ya da farklı bir sağlayıcıda devam edebilirsiniz.

### Me the Tech’in OpenAI, Anthropic veya Google ile resmî bir ortaklığı var mı?

Hayır. Git Diff Patcher (GDP), Me the Tech tarafından geliştirilen bağımsız bir üründür. MCP, OAuth 2.1 ve yerel ajan çalışma zamanları üzerinden entegre olur ve sizi tek bir sağlayıcıya bağımlı bırakmaz.
