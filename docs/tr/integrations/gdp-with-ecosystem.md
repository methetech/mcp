# GDP ile Ekosistem — Yapay Zekâ, Uygulamalar ve Yetkili Hizmetler

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with](../../en/integrations/gdp-with-ecosystem.md)  
> **MCP `doc_id`:** `gdp-with-ecosystem` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

GDP’yi uyumlu yapay zekâ istemcileri, yerel uygulamalar ve yetkili bulut veya web hizmetleri arasında ortak kontrol düzlemi olarak kullanın. Kaydedilen checkpoint bilgi ve kanıtı korur, yürütme yetkisini devretmez. İşlem öncesinde canlı araçları ve hedef izinlerini doğrulayın.

---

GDP’yi uyumlu yapay zekâ istemcileri, yerel uygulamalar ve yetkili bulut veya web hizmetleri arasında ortak kontrol düzlemi olarak kullanın. Kaydedilen checkpoint bilgi ve kanıtı korur, yürütme yetkisini devretmez. İşlem öncesinde canlı araçları ve hedef izinlerini doğrulayın.

## Sağlayıcılar Arası Süreklilik

Yetkili istemciler Task/Lane checkpoint’lerini keşfedebilir ve yerel politika altında devam edebilir. Bir ürünün katalogda yer alması bağlantının etkin olduğunu veya tüm işlemlerin kullanılabildiğini kanıtlamaz.

## Desteklenen Sağlayıcılar ve İstemciler

- **OpenAI** (`gdp-with-openai`): ChatGPT’nin erişimini Codex’in yerel hızıyla birleştirin; tek GDP Desktop politikası, doğrulanmış farklar ve diğer yapay zekalara kesintisiz devirle çalışın. — https://mcp.methe.tech/gdp/ile/openai
- **Anthropic** (`gdp-with-anthropic`): Claude’un mimari derinliğini Claude Code’un terminal hızıyla birleştirin; yerel kanıt, açık onay sınırları ve sağlayıcılar arası taşınabilirlikle kontrolü koruyun. — https://mcp.methe.tech/gdp/ile/anthropic
- **Google** (`gdp-with-google`): Gemini ve Antigravity’yi depolarınıza bağlayın. GDP ile Google Cloud kaynaklarını inceleyin, Search Console’da sitenizi denetleyin ve Merchant Center’daki ürün sorunlarını takip edin. — https://mcp.methe.tech/gdp/ile/google
- **Microsoft** (`gdp-with-microsoft`): İncelenen değişiklikleri GitHub’a yayımlayın, izinli Azure VM’lerini inceleyin ve Windows’ta yetkili WSL2 kontrollerini çalıştırın. — https://mcp.methe.tech/gdp/ile/microsoft
- **Cloudflare** (`gdp-with-cloudflare`): Cloudflare projelerinizi GDP ile inceleyin, değişiklikleri önizleyin ve sonucu doğrulayın. Neyin istendiğini, onaylandığını ve uygulandığını aynı akışta takip edin. — https://mcp.methe.tech/gdp/ile/cloudflare
- **Ollama Inc.** (`gdp-with-ollama`): Kurulu modelleri keşfedin, çıkarımı yerelde çalıştırın ve çıktıların nasıl döneceğini seçin. — https://mcp.methe.tech/gdp/ile/ollama
- **Blender Foundation** (`gdp-with-blender`): Yerel sahneyi inceleyin, görüntü alanını kaydedin ve çalışma alanındaki varlık çıktılarını doğrulayın. — https://mcp.methe.tech/gdp/ile/blender
- **Wix** (`gdp-with-wix`): Wix hesabınızı GDP’ye bağlayın, yetkili sitenizi bulun ve kaynakları inceledikten sonra yapmak istediğiniz değişiklikleri onaylayın. — https://mcp.methe.tech/gdp/ile/wix
- **Unity** (`gdp-with-unity`): GDP’yi kendi cihazınızdaki Unity kurulumuyla kullanın. Seçili projeyle eşleşen editör sürümünü bularak başlayın. — https://mcp.methe.tech/gdp/ile/unity
- **Epic Games** (`gdp-with-epic-games`): Projenize uygun Unreal Engine ortamını bulun ve GDP üzerinden kullanılabilen yerel editör iş akışlarını inceleyin. — https://mcp.methe.tech/gdp/ile/epic-games
- **Godot Foundation** (`gdp-with-godot`): Açık kaynaklı Godot Engine’i cihazınızda GDP ile kullanın. Sahne incelemesinden veya dışa aktarmadan önce projeyi ve editörü doğrulayın. — https://mcp.methe.tech/gdp/ile/godot

- **Pages** (Yayınlar ve bağlantılar, `gdp-with-cloudflare-pages`): Yayınları, proje ayarlarını ve kaynak bağlantılarını inceleyin. Yayın veya geri dönüş işlemini önizleyin. — https://mcp.methe.tech/gdp/ile/cloudflare/pages
- **D1** (Şema, geçiş, koşullu SQL ve geri yükleme, `gdp-with-cloudflare-d1`): Şemayı ve geçiş geçmişini inceleyin. Sıralı SQL geçişlerini, parametreli koşullu D1 yazımlarını veya Time Travel geri yüklemesini önizleyin. — https://mcp.methe.tech/gdp/ile/cloudflare/d1
- **Workers** (Sürümler, rotalar ve depolama, `gdp-with-cloudflare-workers`): Workers, rotalar ve depolamayı inceleyin. Sürüm yüklemeyi veya etkinleştirmeyi önizleyin. — https://mcp.methe.tech/gdp/ile/cloudflare/workers
- **Google Cloud** (Projeler, IAM, Compute, Cloud Run ve Sırlar, `gdp-with-google-cloud`): Çok projeli Google Cloud bağlantılarını keşfedin; Faturalandırma, etkin API’ler, ETag korumalı IAM, Compute Engine VM’leri, Cloud Run, Secret Manager üst verisi, OAuth markaları ve Apps Script projelerini inceleyin; gizli değerleri MCP’ye taşımadan cihaz üstü sır rotasyonu yapın. — https://mcp.methe.tech/gdp/ile/google/cloud
- **Search Console** (Dizine ekleme, arama performansı ve site haritaları, `gdp-with-google-search-console`): Google’ın bir URL hakkında ne bildirdiğini ve hangi standart adresi seçtiğini görün. Mülkünüzün tıklamalarını, gösterimlerini ve arama sorgularını karşılaştırın. — https://mcp.methe.tech/gdp/ile/google/search-console
- **Google Analytics** (GA4 raporları ve gerçek zamanlı veriler, `gdp-with-google-analytics`): Seçtiğiniz mülk ve dönem için GA4 raporlarını okuyun. Yayın veya ölçüm kontrolü sırasında son etkinliği gerçek zamanlı verilerle inceleyin. — https://mcp.methe.tech/gdp/ile/google/analytics
- **PageSpeed Insights** (Lighthouse ve CrUX, `gdp-with-google-pagespeed-insights`): Herkese açık bir URL’yi Lighthouse ile ölçün ve mevcut gerçek kullanıcı verilerini CrUX üzerinden görün. Neyi düzelteceğinize karar vermeden önce veri kapsamını ve cihazı kontrol edin. — https://mcp.methe.tech/gdp/ile/google/pagespeed-insights
- **Tag Manager** (Kapsayıcılar, çalışma alanı değişiklikleri ve yayın, `gdp-with-google-tag-manager`): Tag Manager kapsayıcılarını, çalışma alanlarını, etiketleri, tetikleyicileri ve değişkenleri inceleyin. Kapsayıcı sürümünü yayımlamadan önce değişikliği tam olarak görün. — https://mcp.methe.tech/gdp/ile/google/tag-manager
- **Merchant Center** (Ürünler, ürün sorunları ve promosyonlar, `gdp-with-google-merchant-center`): Ürünlerin neden reddedildiğini inceleyin, uygun ürünleri veya raporları karşılaştırın ve katalog değişikliğini uygulamadan önce önizleyin. — https://mcp.methe.tech/gdp/ile/google/merchant-center
- **Business Profile** (Konumlar, yorumlar ve yerel performans, `gdp-with-google-business-profile`): Doğru Google İşletme Profili konumunu seçin, yorumları ve yerel performansı inceleyin. Yorum yanıtlarını veya çalışma saatlerini güncellemeden önce gözden geçirin. — https://mcp.methe.tech/gdp/ile/google/business-profile
- **GitHub** (Depo yayını, `gdp-with-microsoft-github`): Tam dosya yollarını gözden geçirin, seçili Git değişikliklerini yayımlayın ve uzak commit’i doğrulayın. — https://mcp.methe.tech/gdp/ile/microsoft/github
- **Azure Virtual Machines** (Onaylı VM işlemleri, `gdp-with-microsoft-azure-vms`): Yetkili VM hedeflerini inceleyin ve onaylı işlemleri doğrulayın. — https://mcp.methe.tech/gdp/ile/microsoft/azure-vms
- **WSL2** (Depo kapsamlı doğrulama, `gdp-with-microsoft-wsl2`): Windows’ta GDP’nin onayladığı depoda izinli WSL2 kontrollerini çalıştırın. — https://mcp.methe.tech/gdp/ile/microsoft/wsl2
- **Ollama** (Yerel modeller ve toplu çıkarım, `gdp-with-ollama-ollama`): Kurulu modelleri keşfedin, çıkarımı yerelde çalıştırın ve çıktıların nasıl döneceğini seçin. — https://mcp.methe.tech/gdp/ile/ollama/ollama
- **Blender** (Yerel sahne inceleme ve varlık dışa aktarma, `gdp-with-blender-blender`): Yerel sahneyi inceleyin, görüntü alanını kaydedin ve çalışma alanındaki varlık çıktılarını doğrulayın. — https://mcp.methe.tech/gdp/ile/blender/blender
- **Wix Sites** (Barındırılan site yönetimi, `gdp-with-wix-wix-sites`): Bağlı Wix sitelerini inceleyin ve içerik ya da yayın değişikliklerini gözden geçirin. — https://mcp.methe.tech/gdp/ile/wix/wix-sites
- **Unity Editor** (Yerel editör, `gdp-with-unity-unity-editor`): Unity sahnelerini inceleyin, görünüm görüntülerini kontrol edin ve onaylı derlemeleri çalıştırın. — https://mcp.methe.tech/gdp/ile/unity/unity-editor
- **Unreal Engine** (Yerel editör, `gdp-with-epic-games-unreal-engine`): Onaylı yerel editör oturumunda Unreal seviyelerini ve varlıklarını inceleyin. — https://mcp.methe.tech/gdp/ile/epic-games/unreal-engine
- **Godot Engine** (Yerel editör, `gdp-with-godot-godot-engine`): Godot sahnelerini inceleyin ve proje ön ayarıyla onaylı çıktıyı alın. — https://mcp.methe.tech/gdp/ile/godot/godot-engine
- **ChatGPT** (Resmî Eklenti · Yönetilen MCP, `gdp-with-chatgpt`): Canlı ChatGPT eklentisi veya özel MCP ile bağlanıp depoları inceleyin, doğrulanmış yamalar hazırlayın ve görev devredin. — https://mcp.methe.tech/gdp/ile/openai/chatgpt
- **Codex** (Yerel Ajan · Yönetilen MCP, `gdp-with-codex`): Codex’i GDP MCP’ye bağlayın veya yerel Codex oturumlarını Patch Doctor ve kanıt akışıyla GDP Desktop’tan koordine edin. — https://mcp.methe.tech/gdp/ile/openai/codex
- **Claude** (Yönetilen MCP Bağlayıcısı, `gdp-with-claude`): Claude web, Cowork veya Claude Desktop’ı uzak MCP ile bağlayıp yerel kodu inceleyin, yamaları gözden geçirin ve kanıtları doğrulayın. — https://mcp.methe.tech/gdp/ile/anthropic/claude
- **Claude Code** (Yerel Ajan · Yönetilen MCP, `gdp-with-claude-code`): Terminaldeki Claude Code oturumlarını GDP sürekliliği, çalışma alanı koruması, kanıt kayıtları ve yerel external_agent kontrolüne bağlayın. — https://mcp.methe.tech/gdp/ile/anthropic/claude-code
- **Gemini** (Yönetilen MCP · Gemini CLI, `gdp-with-gemini`): Gemini ve Gemini CLI’ı GDP dosya paketleri, kanıt kontrolleri, düğüm yönlendirmesi ve Antigravity/Codex devirleriyle eşleştirin. — https://mcp.methe.tech/gdp/ile/google/gemini
- **Antigravity** (GitHub eklentisi · Yönetilen MCP, `gdp-with-antigravity`): GDP eklentisini GitHub’dan kurun. Antigravity IDE/CLI oturumlarını koordine edin, görev bağlamını paylaşın ve yetkili cihazlarda çalışmayı doğrulayın. — https://mcp.methe.tech/gdp/ile/google/antigravity

## Sıkça Sorulan Sorular

GDP’nin birden fazla yapay zeka sağlayıcısını nasıl bağladığı, Task ve Lane sürekliliğini nasıl koruduğu, çift yönlü yerel ajan koordinasyonu ve yerel makine yetkisi hakkında sık sorulan sorular.

### GDP neden yalnızca "istemciler" yerine "GDP İle" ifadesini kullanıyor?

GDP, gelen MCP erişimini ve bağlı yerel düğümler ile yetkili hizmetler üzerinden politika denetimli giden işlemleri destekler. Yerel ajanları external_agent ile keşfedin: mevcut oturum adaptörleri Codex, Antigravity, Claude Code, Gemini CLI ve ayrı izinlere bağlı Ollama’yı içerir. OpenCode şemada tanınır, doğrulanmış yürütme adaptörü değildir. İşlem hazırlığı çalışma zamanına, kurulu düğüme ve politikaya göre değişir.

### GDP yapay zekâ istemcilerinin ötesinde çalışır mı?

Ürün kayıtları Cloudflare Pages, D1 ve Workers; Google Cloud, Search Console, Analytics, PageSpeed Insights, Tag Manager, Merchant Center ve Business Profile; GitHub, Azure Virtual Machines, WSL2, Ollama, Blender, Wix Sites, Unity Editor, Unreal Engine ve Godot Engine’i da kapsar. Bunlar farklı entegrasyon yüzeyleridir; herkes için canlı erişim garantisi değildir. İşlem öncesinde etkin araçları, yetkili hedefi, desteklenen işlemi ve gerekli izinleri doğrulayın.

### Her kullanıcı aynı sayıda araca erişebilir mi?

Hayır. Etkin barındırılan MCP tools/list hesabınıza, görünürlük ön ayarınıza ve oturuma; yerel yürütme ise düğüm yetenekleri ve politikaya bağlıdır. Belgelenen sayıyı erişim hakkı saymak yerine sunuluyorsa inspect_server ve inspect_authority kullanın.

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

### GDP yerel LLM modellerini destekliyor mu?

Evet. GDP v1.0.3.0 ile yerel LLM çıkarımı sunmaya başladı. local_model aracısı, yerel politikanın izin verdiği durumlarda kurulu Ollama modellerini keşfeder ve çalıştırır; model çıktısı veridir, yürütme yetkisi değildir. external_agent üzerinden çok turlu Ollama ajan oturumları ayrıca izinlere tabidir.

### GDP Desktop hangi işletim sistemlerinde çalışır?

GDP; Windows 10 (derleme 19041+) ve Windows 11 için yerel GDP Desktop, macOS Apple Silicon (macOS 13+) için GDP Node ve Menü Çubuğu, Linux x86_64 için GDP Node ve sistem tepsisi sunar. macOS ve Linux’ta görsel çalışma alanı için yerel düğüm ve gdp CLI ile GDP Web kullanılır. Uzak istemciler yetkili çevrimiçi düğümleri hedefleyebilir; yetenekler platforma, çalışma zamanına ve yerel politikaya bağlıdır.

### GDP bir yapay zekanın sessizce commit veya push atmasını nasıl engeller?

GDP; depo okuma, yama hazırlama, yerel doğrulama kontrolleri ve Git yayınını birbirinden ayrı aşamalar olarak yönetir. Bir yama testlerden geçse bile Git commit ve push, GDP Desktop yerel yetkisi altında ayrı bir onay adımı olarak kalır.

### Bir yapay zeka işin ortasında kota sınırına veya bağlam sıkıştırmasına takılırsa ne olur?

İlerlemeyi kaybetmek veya neyin bittiğini tahmin etmek yerine GDP dayanıklı işlem kayıtları ve checkpoint’ler tutar. inspect_operation veya verify_operation ile gerçek sonucu doğrulayıp sonraki adıma yeni bir oturumda ya da farklı bir sağlayıcıda devam edebilirsiniz.

### Me the Tech’in OpenAI, Anthropic veya Google ile resmî bir ortaklığı var mı?

Hayır. Git Diff Patcher (GDP), Me the Tech tarafından geliştirilen bağımsız bir üründür. MCP, OAuth 2.1 ve yerel ajan çalışma zamanları üzerinden entegre olur ve sizi tek bir sağlayıcıya bağımlı bırakmaz.
