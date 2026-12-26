# SSS: OpenAI, Anthropic ve Google ile GDP (ChatGPT, Codex, Claude, Gemini, Antigravity)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with](../../en/faq/faq-gdp-integrations.md)  
> **MCP `doc_id`:** `faq-gdp-integrations` · **Koleksiyon:** `faq` · **Güncelleme:** 2026-12-26

102 adet sayfa bazlı yanıtlanmış soru (10 kaynak bölüm).

---

## GDP Ekosistem Merkezi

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

## OpenAI

ChatGPT ve OpenAI Codex’i GDP’ye bağlama, resmî eklenti ile özel MCP farkı, plan uyumluluğu ve OpenAI dışına görev devri hakkında sık sorulan sorular.

### ChatGPT ve Codex, GDP içinde birbirini nasıl tamamlar?

ChatGPT uzak planlama, mobil inceleme, mimari değerlendirme ve doğrulanmış farkları her yerden kontrol etmek için güçlüdür. Codex ise yerel dal üzerinde hızlı uygulama ve test döngüleri için öne çıkar. GDP ikisini aynı Task, Lane ve yerel politika altında birleştirir.

### GDP’nin onaylı resmî bir ChatGPT eklentisi var mı?

Evet. Git Diff Patcher, ChatGPT Eklentileri’nde yayındadır ve OAuth 2.1 ile doğrudan https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır. Uygun Business, Enterprise ve Edu çalışma alanlarında özel MCP sunucusu olarak da eklenebilir.

### ChatGPT’de GDP kullanmak için Developer Mode açmam gerekiyor mu?

Hayır. Ne onaylı ChatGPT eklentisinde ne de standart özel MCP sunucu eklentisi akışında Developer Mode açmanız gerekir.

### ChatGPT planlarına göre MCP yetkileri değişiyor mu?

Evet, erişim kapsamı OpenAI’ın plan bazlı eklenti ve MCP kurallarına bağlıdır. Web üzerinde tam yazma yetkili özel MCP sunucuları çalışma alanı planına ve yönetici rolüne bağlıdır; canlı ChatGPT eklentisi ise eklentilerin açık olduğu hesaplarda en doğrudan başlangıç yolunu sunar.

### GDP yerel Codex CLI veya uygulama oturumlarımı yönetebilir mi?

Evet. Hesaba bağlı bağlantınız external_agent aracını sunduğunda ve Windows makinenizde Codex kurulu ve uygun durumda olduğunda, GDP Desktop açık izin politikanız altında sınırlı yerel Codex oturumlarını keşfedip yönetebilir.

### ChatGPT’de başlattığım bir düzenlemeye Codex’te nasıl devam ederim?

ChatGPT’den checkpoint_context ile ilgili dosya yollarını ve sonraki adımı içeren yapısal bir checkpoint kaydetmesini isteyin. Codex’te inspect_task_context ve resume_context çağrıldığında doğrulanmış görev durumu doğrudan devralınır.

### Codex’te yaptığım işi ikinci bir göz için Claude veya Antigravity’ye devredebilir miyim?

Evet. GDP checkpoint’leri ve kanıt kayıtları sağlayıcıdan bağımsızdır. Uygulamayı Codex’te tamamlayıp farkları ve test çıktılarını anında Claude, Claude Code, Gemini veya Antigravity ile denetleyebilirsiniz.

### GDP benim OpenAI API anahtarımı veya ChatGPT şifremi görür mü?

Asla. OpenAI kimlik doğrulamanız tamamen OpenAI uygulamaları ve CLI içinde kalır. GDP yalnızca kendi OAuth 2.1 oturumunu ve yerel GDP Desktop yetkilendirmesini yönetir.

### Codex, GDP Desktop’ın engellenen komutlarını veya Acil Durdurma’yı aşabilir mi?

Hayır. GDP Desktop üzerinden yürütülen veya external_agent ile koordine edilen her işlem onaylı depo sınırlarına, engellenen komut listesine ve Acil Durdurma kuralına uymak zorundadır.

### Codex testleri geçtikten sonra bile Git yayını neden ayrı bir adımdır?

Testlerin geçmesi ile uzak dala commit göndermek farklı risk sınırlarıdır. GDP, hiçbir değişikliğin sessizce yayımlanmaması için Git commit ve push yetkisini yerel Desktop onayında ayrı tutar.

## Anthropic

Claude ve Claude Code’u GDP’ye bağlama, uzak MCP bağlayıcı izinleri, yerel external_agent koordinasyonu ve sağlayıcılar arası devir hakkında sık sorulan sorular.

### Claude ve Claude Code, GDP üzerinden birlikte nasıl çalışır?

Claude web veya Claude Desktop üzerinden mimari tasarım, teknik kapsam ve bağımsız kod incelemesi yürütür; Claude Code ise terminalde hızlı düzenleme ve test döngülerini çalıştırır. GDP ikisini doğrulanabilir kayıtlarla tek Task ve Lane altında birleştirir.

### Hangi Claude planları GDP uzak MCP bağlayıcısını destekler?

Uzak MCP özel bağlayıcıları Free, Pro, Max, Ultra, Team ve Enterprise planlarında Claude, Cowork ve Claude Desktop üzerinde kullanılabilir. Free hesapları bir özel bağlayıcıyla sınırlıdır; Team ve Enterprise kuruluşlarında ekleme yetkisi yöneticilerdedir.

### Claude bulutta çalışıyorken Windows bilgisayarımdaki depoya nasıl ulaşır?

Claude, HTTPS üzerinden https://mcp.methe.tech/gdp/mcp adresindeki yönetilen GDP geçidine bağlanır. Windows bilgisayardaki GDP Desktop ise geçide giden kimlik doğrulamalı bir bağlantı kurar; bilgisayarınızda dışa açık port açmanız gerekmez.

### Claude Code zaten yerelde dosya düzenliyorsa neden GDP ile birlikte kullanmalıyım?

GDP; sağlayıcılar arası süreklilik (ChatGPT, Codex, Gemini veya Antigravity’ye devir), çoklu ajan çakışma koruması, Patch Doctor geri alma geçmişi, GDP Web üzerinden uzaktan izleme ve ayrı Git yayın kapıları ekler.

### ChatGPT veya Claude web üzerinden yerel bir Claude Code oturumu başlatıp izleyebilir miyim?

Evet; hesaba bağlı bağlantınız external_agent aracını sunuyorsa ve yetkili Windows cihazınızda Claude Code kurulu ve uygunsa başlatıp izleyebilirsiniz. Her iletimde kesin session_id, çalışma zamanı nesli ve idempotency koruması uygulanır.

### Uzun bir Claude veya Claude Code oturumu bağlam sıkıştırmasına ya da limite takılırsa ne olur?

Sohbet veya sağlayıcı değiştirmeden önce checkpoint_context ile sınırlı bir GDP checkpoint’i kaydedin. Yeni bir Claude oturumu — ya da Codex, Gemini veya Antigravity — hedefleri, değişmezleri ve kanıt referanslarını doğrudan devralabilir.

### Claude Desktop ve Claude Code aynı onaylı depoda güvenle çalışabilir mi?

Evet. GDP Desktop depo sınırlarını korur ve çalışma alanı koordinasyon durumunu paylaşır; böylece paralel veya ardışık oturumlar aktif kapsamları ve commitlenmemiş farkları görür.

### GDP, Anthropic token kullanımım için ek komisyon alır mı?

Hayır. Claude aboneliğiniz veya Anthropic kullanımınız tamamen sizinle Anthropic arasında kalır; Me the Tech hiçbir model token komisyonu almaz.

### Kuruluşlar GDP’yi tüm Claude Team veya Enterprise üyeleri için tek seferde yayımlayabilir mi?

Evet. Organization Owners, Primary Owners veya yetkili Library yöneticileri Organization settings → Connectors → Add → Custom → Web üzerinden https://mcp.methe.tech/gdp/mcp adresini ekleyebilir; üyeler kendi Me the Tech OAuth yetkilendirmesiyle bağlanır.

### Claude bağlayıcısını yetkilendirmek Claude’a otomatik yazma izni verir mi?

Hayır. Bağlayıcı yetkilendirmesi yalnızca kimliği doğrulanmış MCP erişimi kurar. Her depo için GDP Desktop Inspect’te açık onay gerekir ve seçili yerel politika modunuz geçerliliğini korur.

## Google

Gemini, Gemini CLI ve Antigravity’yi GDP Desktop ile eşleştirme, çoklu düğüm yönlendirmesi, süreklilik checkpoint’leri ve sağlayıcılar arası devir hakkında sık sorulan sorular.

### Gemini ve Antigravity bir GDP iş akışında birbirini nasıl tamamlar?

Gemini geniş bağlamlı depo analizi, çok dosyalı bağımlılık takibi ve günlük sentezinde öne çıkar; Antigravity ise çok adımlı araç kullanımıyla IDE ve CLI uygulamasında güçlüdür. GDP ikisini yapısal dosya paketleri, ortak checkpoint’ler ve yerel doğrulamayla birleştirir.

### Antigravity IDE veya CLI’ı GDP’ye nasıl bağlarım?

Antigravity’de barındırılan GDP MCP uç noktasını (https://mcp.methe.tech/gdp/mcp) ekleyin veya GDP eklentisini kurun, tarayıcı OAuth yetkilendirmesini tamamlayın ve onaylı depolarınızla GDP Desktop’ı açık tutun.

### GDP, Antigravity’nin doğal dosya ve terminal araçlarının yerini mi alır?

Hayır. Doğrulanmış yerel çalışma alanında Antigravity hızlı doğal editör ve terminal araçlarını kullanmaya devam eder; GDP ise süreklilik checkpoint’leri, Agora çalışma alanı koordinasyonu, kanıt doğrulaması, çoklu düğüm yönlendirmesi ve kontrollü Git yayını için ortak kontrol düzlemi olur.

### GDP, external_agent üzerinden yerel Antigravity veya Gemini CLI oturumlarını koordine edebilir mi?

Evet. GDP Desktop kurulu ve uygun durumdaki Antigravity ve Gemini CLI çalışma zamanlarını yerel izin modunuz, kesin oturum kimlikleri, olay imleçleri ve Acil Durdurma sınırlarıyla yönetebilir.

### GDP, Gemini’nin büyük kod depolarını temizce okumasını nasıl sağlar?

suggest_file_pack, search_repo ve read_files gibi araçlar, eski manuel yüklemeler yerine onaylı makinenizden güncel ve hedefli depo dilimlerini doğrudan toplar.

### Antigravity’de başlattığım bir projeden bir parçayı Codex veya Claude Code’a devredebilir miyim?

Evet. Doğrulanmış ilerlemeyi ve kesin dosya kapsamını checkpoint_context ile kaydedip çalışma alanı kapsamlarını kontrol ederek Codex veya Claude Code’un aynı GDP şeridinden temizce devam etmesini sağlayabilirsiniz.

### Antigravity, GDP üzerinden başka bir Windows bilgisayarı yönetebilir mi?

Evet. Çoklu düğüm yönlendirmesiyle (list_gdp_nodes, select_gdp_node, get_selected_gdp_node) özel IP tanımlamadan veya SSH portu açmadan hesabınıza bağlı başka bir yetkili Windows GDP Desktop cihazını hedefleyebilirsiniz.

### GDP, Google AI veya Gemini kotalarımı yeniden satar mı?

Hayır. Google, Gemini ve Antigravity planlarınız sıfır token komisyonuyla GDP’den tamamen ayrı kalır.

### Paralel Antigravity ajanları çalışırken commitlenmemiş değişiklikler nasıl korunur?

GDP’nin çalışma alanı koordinasyonu, Agora kroniği ve Patch Doctor ön-görüntü kontrolleri aktif kapsamları görünür kılar ve paralel yerel emeğin sessizce ezilmesini engeller.

### Antigravity’yi macOS veya Linux’ta çalıştırıyorsam GDP’yi kullanabilir miyim?

GDP Desktop yerel politika yürütmesi şu anda Windows üzerindedir. Ancak macOS veya Linux’taki Antigravity ya da Gemini istemcisi https://mcp.methe.tech/gdp/mcp üzerinden hesabınıza bağlı çevrimiçi bir Windows GDP Desktop düğümüne uzaktan bağlanabilir.

## ChatGPT

Resmî ChatGPT eklentisi, özel MCP kurulumu, OAuth oturumu, plan sınırları ve güvenli yerel depo kontrolü hakkında pratik sorular.

### Resmî ChatGPT eklentisini mi yoksa Add custom MCP server yolunu mu kullanmalıyım?

Erişebiliyorsanız doğrudan ChatGPT Eklentileri’ndeki onaylı Git Diff Patcher eklentisiyle başlayın; manuel ayar gerektirmeden https://mcp.methe.tech/gdp/mcp adresine bağlanır. Özel uygulamaları yöneten Business, Enterprise veya Edu çalışma alanlarında yöneticiler aynı uç noktayı Add custom MCP server ile de ekleyebilir.

### Yetkilendirme yaptığım halde ChatGPT neden GDP bağlı değil diyebilir?

OAuth yalnızca ChatGPT hesabınızı GDP geçidine bağlar; depo işlemleri için Windows bilgisayarınızda GDP Desktop’ın çevrimiçi olması ve en az bir deponun Inspect’te açılıp onaylanması gerekir. Araçlar eski görünüyorsa ChatGPT’de araç keşfini yenileyin.

### ChatGPT sabit diskimdeki tüm klasörleri okuyabilir mi?

Hayır. ChatGPT yalnızca GDP Desktop Inspect içinde açıkça açıp onayladığınız depolarla etkileşebilir. Bilgisayarınızdaki diğer tüm klasörler görünmez ve erişilemez kalır.

### ChatGPT dosyaları bozmadan kod değişikliğini nasıl uygular?

ChatGPT yapısal yamaları submit_patch ve doctor_patch üzerinden gönderir. Patch Doctor yazma öncesi dosya durumunu ve hunk bağlamını doğrular; GDP Desktop ise uygulanan her değişiklik için geri alma geçmişi tutar.

### ChatGPT’den gelen her yamayı tek tek manuel onaylayabilir miyim?

Evet. GDP Desktop’ı Approval moduna aldığınızda gelen her yama ve terminal kontrolü diske dokunmadan önce Inspect’te açık onayınızı bekler.

### Windows bilgisayarım evde açıkken telefonumdaki ChatGPT’den depomu kontrol edebilir miyim?

Evet. Windows GDP Desktop düğümünüz çevrimiçi olduğu ve seçtiğiniz yerel politika izin verdiği sürece mobil ChatGPT’den depolarınızı inceleyip görev kuyruklayabilirsiniz.

### ChatGPT Pro hesabımda özel MCP sunucusunda neden yalnızca okuma/getirme araçları göründü?

OpenAI, web üzerinde tam yazma yetkili özel MCP sunucusu izinlerini şu anda belirli çalışma alanı planlarına (Business, Enterprise, Edu gibi) bağlamaktadır. Güncel plan kapsamı için OpenAI kılavuzunu kontrol edin veya açık olan hesaplarda resmî eklenti akışını kullanın.

### ChatGPT’de yürüttüğüm bir oturumu Codex veya Antigravity’ye nasıl aktarırım?

ChatGPT’den güncel hedefi, doğrulanmış değişiklikleri ve sonraki adımı checkpoint_context ile kaydetmesini isteyin. Ardından Codex veya Antigravity’yi açıp aynı depoda resume_context çağırın.

### GDP depo kodlarımı OpenAI modellerini eğitmek için gönderir mi?

GDP yalnızca etkin sohbetinizdeki araç çağrılarının istediği kesin dosyaları veya farkları döndürür. Veri saklama ve eğitim ayarları tamamen sizin kendi OpenAI hesap veya çalışma alanı gizlilik politikanıza tabidir.

### ChatGPT’nin bilgisayarıma erişimini nasıl keserim?

Bağlı oturumları istediğiniz zaman Me the Tech profilinizden veya GDP Desktop Connections ekranından iptal edebilir, yerel yürütmeyi ise GDP Desktop’taki Acil Durdurma ile anında durdurabilirsiniz.

## Codex

Codex’i GDP MCP’ye bağlama, yerel Codex oturumlarını external_agent ile yönetme, çalışma alanı kapsam koruması ve sağlayıcılar arası devir hakkında sorular.

### Codex, GDP ile hangi iki yönde çalışır?

Gelen yönde Codex, https://mcp.methe.tech/gdp/mcp üzerinden MCP istemcisi olarak bağlanıp checkpoint okur, kapsam koordine eder ve yamaları kanıtlar. Giden yönde ise GDP Desktop, başka bir yapay zekadan gelen istekle yerel Codex oturumlarını external_agent üzerinden keşfedip yönetebilir.

### Codex bağlantısında OAuth ekranında doğru istemci kimliği nasıl görünür?

Codex’i her zaman https://mcp.methe.tech/gdp/mcp uç noktasına standart OAuth MCP keşfiyle bağlayın. GDP OAuth geçidi Codex istemci üstverisini doğrudan tanır ve onay öncesinde Codex kimliğini açıkça gösterir.

### GDP, Codex’in IDE’deki commitlenmemiş düzenlemelerimi ezmesini nasıl önler?

Codex düzenleme öncesinde inspect_workspace_coordination ve inspect_workspace_chronicle araçlarını kontrol edebilir; GDP Desktop ise değişen her dosyayı Inspect’te geri alma geçmişi ve seçici Git yayınıyla sunar.

### Codex turunun bitmesi GDP tarafından otomatik doğrulama sayılır mı?

Hayır. GDP sözleşmesinde tamamlanan bir tur tek başına başarı kanıtı değildir. Bir görevi tamamlandı saymadan veya yayımlamadan önce gerçek git farkları, testler ve çıkış kodları GDP üzerinden doğrulanır.

### Bir Codex isteği zaman aşımına uğrarsa aynı işin iki kez çalışması nasıl engellenir?

external_agent gönderimleri kesin idempotency_key, session_id ve expected_runtime_generation alanları taşır. Yanıt gecikirse GDP körü körüne yeni yazma başlatmak yerine mevcut işlemin durumunu uzlaştırır.

### Codex, Claude veya Antigravity’de başlamış bir göreve devam edebilir mi?

Evet. GDP checkpoint’leri sağlayıcıdan bağımsız Task/Lane kaydında tutulduğu için Codex discover_contexts ve resume_context ile Claude, ChatGPT, Gemini veya Antigravity’de başlamış işi devralabilir.

### Codex’i yalnızca tek bir depoyla veya adım adım onayla sınırlandırabilir miyim?

Evet. GDP Desktop depo bazlı onay ve açık harici ajan izin modları (her işlemde onay, yalnızca seçili depo veya tüm onaylı depolar) uygular.

### GDP yerel Codex CLI kurulumumun yerini mi alır?

Hayır. Codex kendi OpenAI hesabınızla bilgisayarınızda kurulu kalır; GDP bunun etrafında süreklilik, kanıt ve yerel politika kontrolü sağlar.

### Commit öncesinde Codex’in neleri değiştirdiğini nasıl incelerim?

GDP Desktop Inspect sekmesinde dosya farklarını inceleyebilir, kontrol çıktılarını doğrulayabilir, gerekirse parçaları düzenleyip yalnızca istediğiniz yolları seçici olarak yayımlayabilirsiniz.

### Çalışan bir Codex external_agent oturumunu anında durdurabilir miyim?

Evet. Aktif turu GDP üzerinden iptal edebilir veya GDP Desktop’taki Acil Durdurma ile yerel ajan çalışmasını anında kesebilirsiniz.

## Claude

Claude ve Claude Desktop’ı uzak MCP ile GDP’ye bağlama, kurumsal bağlayıcılar, yerel onay sınırları ve sağlayıcılar arası devir hakkında sorular.

### GDP’yi Claude web veya Claude Desktop’a nasıl eklerim?

Customize → Connectors → + Add → Add custom connector yolunu açın; ad olarak Git Diff Patcher, uç nokta olarak https://mcp.methe.tech/gdp/mcp girin ve Me the Tech hesabınızla tarayıcı OAuth adımını tamamlayın.

### Claude Free planıyla GDP uzak MCP bağlayıcısını kullanabilir miyim?

Evet. Anthropic uzak özel MCP bağlayıcılarını Free, Pro, Max, Ultra, Team ve Enterprise planlarında destekler; Free hesapları bir özel bağlayıcıyla sınırlıdır.

### Bağlantıyı kurduğum halde Claude sohbetinde GDP araçları neden görünmüyor?

İlgili sohbetin içinde + menüsü → Connectors bölümünden Git Diff Patcher’ı etkinleştirin. Araçlar yine eksikse araç keşfini yenileyin ve GDP Desktop’ın çevrimiçi olduğunu doğrulayın.

### Claude benim incelemem olmadan doğrudan dosya değiştirebilir mi?

Yalnızca GDP Desktop’ta buna izin veren bir yerel politika modunu açıkça seçerseniz. Approval modunda Claude’un önerdiği her yama ve kontrol Inspect’te manuel onayınızı bekler.

### Team ve Enterprise yöneticileri GDP’yi tüm ekip için nasıl tanımlar?

Owners, Primary Owners veya Manage access to Libraries yetkili yöneticiler Organization settings → Connectors → Add → Custom → Web bölümünden https://mcp.methe.tech/gdp/mcp adresini ekler; her üye kendi Me the Tech hesabı ve yerel Desktop düğümüyle bağlanır.

### Claude, Codex veya Antigravity’nin ürettiği yamaları denetleyebilir mi?

Evet. GDP’nin en güçlü akışlarından biri budur: bir uygulama ajanı yerelde geliştirme ve test yaparken Claude aynı GDP şeridindeki gerçek farkı, kanıt fişlerini ve kontrol çıktılarını bağımsızca denetler.

### Claude’daki bir tasarım sohbetini Claude Code’a nasıl devrederim?

Claude’dan değişmezleri, dosya yollarını ve sonraki adımları içeren bir checkpoint’i checkpoint_context ile kaydetmesini isteyin; ardından Claude Code’da resume_context çağırın.

### Claude’un Windows bilgisayarıma yerel ağ erişimine ihtiyacı var mı?

Hayır. Claude yalnızca HTTPS üzerinden https://mcp.methe.tech/gdp/mcp adresine bağlanır; GDP Desktop ise onaylı işleri kendi şifreli giden bağlantısıyla alır.

### Claude bir kontrolü beklerken bilgisayarım uyku moduna geçerse ne olur?

GDP asla sahte tamamlandı bilgisi üretmez. İşlem açıkça beklemede veya düğüm erişilemez olarak görünür; bilgisayarınız yeniden çevrimiçi olduğunda yineleme kararı vermeden önce kesin işlem kaydını inceleyebilirsiniz.

### Tek Claude bağlayıcısıyla birden fazla Windows bilgisayara erişebilir miyim?

Evet. Çoklu bilgisayar destekleyen GDP planlarında her GDP Desktop cihazını Me the Tech hesabınıza bağlayıp Claude içinden list_gdp_nodes ve select_gdp_node ile tam hedef cihazı seçebilirsiniz.

## Claude Code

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

## Gemini

Gemini ve Gemini CLI’ı GDP’ye bağlama, yapısal dosya paketleri, çoklu düğüm yönlendirmesi, yerel yetki ve Antigravity/Codex devirleri hakkında sorular.

### Gemini, GDP üzerinden yerel kod depolarına nasıl bağlanır?

MCP destekli Gemini iş akışları ve Gemini CLI, OAuth 2.1 ile ortak https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır; Windows makinenizdeki GDP Desktop ise depo onayını ve yerel yürütme politikasını uygular.

### Çok sağlayıcılı bir GDP akışında Gemini’nin en güçlü olduğu alan nedir?

Gemini; suggest_file_pack ve read_files ile kod tabanının geniş bölümlerini analiz etme, çok dosyalı bağımlılıkları izleme ve günlükleri tarama konusunda öne çıkar; ardından bir uygulama ajanı için temiz bir GDP checkpoint’i bırakır.

### GDP Desktop yerel Gemini CLI oturumlarını external_agent ile koordine edebilir mi?

Evet. GDP Desktop’ın external_agent çalışma zamanı, açık depo ve onay politikanız altında kurulu ve uygun yerel Gemini CLI oturumlarını keşfedip koordine edebilir.

### Gemini’de çıkardığım kök neden analizini doğrudan Antigravity’ye nasıl devrederim?

Gemini’den doğrulanmış kök nedeni, dosya yollarını ve kabul kontrollerini checkpoint_context ile kaydetmesini isteyin. Aynı depoda Antigravity’yi açıp resume_context çağırdığınızda uygulamaya anında başlanabilir.

### Gemini birden fazla Windows bilgisayardaki depoları inceleyebilir mi?

Evet. Çoklu bilgisayar destekleyen GDP planlarında Gemini, dosya okumadan önce list_gdp_nodes ile çevrimiçi cihazları listeleyip select_gdp_node ile kesin hedef cihazı seçebilir.

### MCP yetkilendirmesi verdiğimde Gemini otomatik yazma izni alır mı?

Hayır. Her deponun GDP Desktop Inspect’te açıkça açılıp onaylanması gerekir; yazma ve kontrol işlemleri seçtiğiniz yerel politika moduna tabidir.

### GDP, Gemini planlarındaki uydurma dosya yollarını nasıl engeller?

Gemini canlı depo ağacını, aramaları ve güncel farkları doğrudan GDP araçlarından (list_files, search_repo, git_diff) okur; önerilen yamalar diske dokunmadan önce doctor_patch ile doğrulanır.

### Aynı görevde Gemini’yi Codex veya Claude ile birlikte kullanabilir miyim?

Evet. Araştırmayı Gemini’da başlatın, uygulamayı Codex veya Claude Code’da yapın, denetimi Claude’da tamamlayın — GDP hepsi boyunca tek bir Task ve Lane sürekliliği korur.

### Gemini API veya Google abonelik token’larım için Me the Tech’e ödeme yapar mıyım?

Hayır. Google ve Gemini abonelikleriniz sıfır komisyonla tamamen sizde kalır.

### Gemini’nin önerdiği her değişikliği uygulamadan önce incelemek istersem ne yapmalıyım?

GDP Desktop’ı Approval modunda tutun. submit_patch ile gelen her yama satır satır inceleme ve tek tıkla geri alma güvencesiyle Inspect’te bekler.

## Antigravity

Antigravity IDE ve CLI’ı GDP’ye bağlama, Agora koordinasyonu, çoklu düğüm yönlendirmesi, kanıt zorunluluğu ve sağlayıcılar arası devir hakkında sorular.

### GDP, Antigravity IDE ve CLI’ı nasıl tamamlar?

Antigravity hızlı yerel ajan düzenlemesi ve terminal yürütmesi sunarken; GDP oturumlar arası Task/Lane sürekliliği, Agora çalışma alanı koordinasyonu, kanıt doğrulaması, çoklu düğüm yönlendirmesi ve kontrollü Git yayını için ortak kontrol düzlemi olur.

### Antigravity’yi GDP’ye nasıl bağlarım?

Antigravity MCP sunucularına https://mcp.methe.tech/gdp/mcp adresini ekleyin (veya GDP eklentisini etkinleştirin), tarayıcı OAuth oturumunu tamamlayın ve onaylı depolarınızla GDP Desktop’ı açık tutun.

### Antigravity kapsamlı işlere başlamadan önce neden inspect_task_context çağırmalıdır?

inspect_task_context oturumu aktif depo, Task, Lane, kapsam talepleri, Agora tartışmaları ve son kontroller hakkında bilgilendirir; böylece Antigravity başka bir ekip arkadaşıyla veya paralel ajanla çakışmaz.

### Antigravity, GDP kullanarak başka bir bilgisayara iş yönlendirebilir mi?

Evet. list_gdp_nodes, select_gdp_node ve get_selected_gdp_node araçlarıyla başka bir yetkili GDP Desktop cihazını dinamik olarak hedefleyebilir ve o uzak düğüm için GDP’nin aracılı yama/kontrol araçlarını kullanır.

### GDP, Antigravity çalışma alanımdaki ilgisiz yerel değişiklikleri nasıl korur?

GDP’nin çalışma alanı koordinasyonu ve kronik kayıtları aktif kapsamları izler; Antigravity’nin ilgisiz düzenlemeleri korumasını ve yalnızca hedeflenen kesin yolları yayımlamasını sağlar.

### Uzun bir Antigravity oturumunu ChatGPT, Codex veya Claude’a nasıl devrederim?

Oturumu bitirmeden veya sıkıştırma öncesinde checkpoint_context çağırın. Aynı GDP hesabına ve çalışma alanına yetkili başka herhangi bir yapay zeka resume_context ile doğrulanmış kanıt referanslarıyla devam edebilir.

### ChatGPT veya Claude gibi başka bir yapay zeka yerel Antigravity oturumu başlatabilir mi?

Evet. external_agent kullanılabilir ve Antigravity yerelde kurulu ve uygunsa, GDP Desktop yerel politika modunuz altında sınırlı Antigravity oturumları oluşturabilir, izleyebilir ve mesaj gönderebilir.

### GDP, Antigravity’nin doğrulama olmadan otomatik Git push atmasına izin verir mi?

Hayır. GDP’nin İddia ≠ Kanıt sözleşmesinde request_git_publication yalnızca gerçek doğrulama kanıtları oluştuktan sonra kesin yollar için yapılan ayrı bir adımdır; yerel Git yetkisi GDP Desktop’ta kalır.

### Bir Antigravity oturumu kota veya bağlam sınırına ulaşırsa ne olur?

GDP checkpoint’leri ve dayanıklı işlem kayıtları sayesinde durum kaybolmaz. Bekleyen işlemleri inspect_operation veya await_gdp_cycle ile uzlaştırıp yeni bir oturumda ya da başka bir sağlayıcıda temizce devam edebilirsiniz.

### GDP hem Antigravity IDE hem de Antigravity CLI ile çalışır mı?

Evet. İkisi de aynı yönetilen https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır ve aynı Task, Lane, Agora ve GDP Desktop kontrol düzlemini paylaşır.
