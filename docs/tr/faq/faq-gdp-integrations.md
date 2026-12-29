# SSS: GDP entegrasyonları — AI istemcileri, bulut, web, ticaret ve yerel uygulamalar

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with](../../en/faq/faq-gdp-integrations.md)  
> **MCP `doc_id`:** `faq-gdp-integrations` · **Koleksiyon:** `faq` · **Güncelleme:** 2026-12-26

257 adet sayfa bazlı yanıtlanmış soru (37 kaynak bölüm).

---

## GDP Ekosistem Merkezi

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

## OpenAI — sağlayıcı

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

## Anthropic — sağlayıcı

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

## Google — sağlayıcı

GDP ile Gemini, Antigravity, Google Cloud, web ölçümü ve ticaret ürünlerini kullanma hakkında sık sorulan sorular.

### GDP üzerinden hangi Google ürünlerini kullanabilirim?

Google rehberleri Gemini, Antigravity, Google Cloud, Search Console, Google Analytics, PageSpeed Insights, Tag Manager, Merchant Center ve İşletme Profili’ni kapsar. Kaynak erişimi ilgili bağlantıya ve ürün izinlerine bağlıdır.

### Tek bir URL’nin arama, analiz ve performans verilerine birlikte bakabilir miyim?

Evet. PageSpeed ve CrUX için audit_url_full kullanın. Aynı incelemeye mevcut arama ve trafik verilerini eklemek için bağlı Search Console mülkünü ve GA4 mülk kimliğini verin.

### Google Cloud için hangi bağlantıyı kullanmalıyım?

Hedef proje için çevrimiçi GDP Node üzerindeki onaylı Google Cloud bağlantısını kullanın. Search Console, Analytics ve ticaret işlemlerinde ilgili Google ürünü için verilen yetki kullanılır.

### Gemini ve Antigravity bir GDP iş akışında birbirini nasıl tamamlar?

Gemini geniş bağlamlı depo analizi, çok dosyalı bağımlılık takibi ve günlük sentezinde öne çıkar; Antigravity ise çok adımlı araç kullanımıyla IDE ve CLI uygulamasında güçlüdür. GDP ikisini yapısal dosya paketleri, ortak checkpoint’ler ve yerel doğrulamayla birleştirir.

### Antigravity IDE veya CLI’ı GDP’ye nasıl bağlarım?

Halka açık GDP eklentisini agy plugin install https://github.com/methetech/gdp-agy ile kurup tarayıcıda OAuth (PKCE) yetkilendirmesini tamamlayın. Elle MCP kurulumu için https://mcp.methe.tech/gdp/mcp kullanılır. Hesaba bağlı süreklilik çevrimiçi cihaz olmadan çalışabilir; yerel depo işlemleri için yetkili çevrimiçi GDP Desktop veya GDP Node ve yerel politika izni gerekir.

### GDP, Antigravity’nin doğal dosya ve terminal araçlarının yerini mi alır?

Hayır. Doğrulanmış yerel çalışma alanında Antigravity hızlı doğal editör ve terminal araçlarını kullanmaya devam eder; GDP ise süreklilik checkpoint’leri, Agora çalışma alanı koordinasyonu, kanıt doğrulaması, çoklu düğüm yönlendirmesi ve kontrollü Git yayını için ortak kontrol düzlemi olur.

### GDP, external_agent üzerinden yerel Antigravity veya Gemini CLI oturumlarını koordine edebilir mi?

Evet. GDP Desktop kurulu ve uygun durumdaki Antigravity ve Gemini CLI çalışma zamanlarını yerel izin modunuz, kesin oturum kimlikleri, olay imleçleri ve Acil Durdurma sınırlarıyla yönetebilir.

### GDP, Gemini’nin büyük kod depolarını temizce okumasını nasıl sağlar?

suggest_file_pack, search_repo ve read_files gibi araçlar, eski manuel yüklemeler yerine onaylı makinenizden güncel ve hedefli depo dilimlerini doğrudan toplar.

### Antigravity’de başlattığım bir projeden bir parçayı Codex veya Claude Code’a devredebilir miyim?

Evet. Doğrulanmış ilerlemeyi ve kesin dosya kapsamını checkpoint_context ile kaydedip çalışma alanı kapsamlarını kontrol ederek Codex veya Claude Code’un aynı GDP şeridinden temizce devam etmesini sağlayabilirsiniz.

### Antigravity, GDP üzerinden başka bir Windows bilgisayarı yönetebilir mi?

Evet. Çoklu düğüm yönlendirmesiyle (list_gdp_nodes, select_gdp_node, get_selected_gdp_node) özel IP tanımlamadan veya SSH portu açmadan hesabınıza bağlı Windows, macOS ya da Linux üzerindeki başka bir çevrimiçi yetkili GDP Desktop veya GDP Node’u hedefleyebilirsiniz. Sunulan işlemler hedef yeteneğe ve yerel politikaya bağlıdır.

### GDP, Google AI veya Gemini kotalarımı yeniden satar mı?

Hayır. Google, Gemini ve Antigravity planlarınız sıfır token komisyonuyla GDP’den tamamen ayrı kalır.

### Paralel Antigravity ajanları çalışırken commitlenmemiş değişiklikler nasıl korunur?

GDP’nin çalışma alanı koordinasyonu, Agora kroniği ve Patch Doctor ön-görüntü kontrolleri aktif kapsamları görünür kılar ve paralel yerel emeğin sessizce ezilmesini engeller.

### macOS veya Linux’taki Antigravity’den GDP’ye bağlanabilir miyim?

Evet. Halka açık eklentiyi kurun veya https://mcp.methe.tech/gdp/mcp üzerinden bağlanın. Yetkili çevrimiçi hedefler Windows GDP Desktop (Windows 10 build 19041+ veya Windows 11), macOS GDP Node (Apple Silicon, macOS 13+) ve Linux GDP Node (x86_64) olabilir. macOS ve Linux’ta GDP Node ve gdp CLI görsel inceleme için GDP Web ile birlikte çalışır. İşlem öncesi çalışma zamanı yeteneğini ve yerel politikayı doğrulayın.

## Microsoft — sağlayıcı

GDP ile kullanabileceğiniz Microsoft ürünleri.

### Hangi Microsoft ürünlerini GDP üzerinden kullanabilirim?

İncelenen değişiklikleri yayımlamak için GitHub’ı, yetkili hedef işlemleri için Azure Virtual Machines’i, Windows GDP cihazında kapsamı belirlenmiş kontroller için WSL2’yi kullanabilirsiniz.

### Azure VM işlemlerine kim yetki verir?

Belirli planı yürütmeden önce bir kullanıcı onaylamalıdır. Azure bağlantısının da hedefte işlem yetkisi olmalıdır.

### WSL2 izni tüm depoları kapsar mı?

İzin belirli bir onaylı depoya, dağıtıma ve root olmayan kullanıcıya bağlıdır.

### Push işlemini hangi izinler kontrol eder?

GDP, deponun yerel yayın politikasını kontrol eder. GitHub ise yerel Git kimlik bilgilerinin hedef uzak depoya ve dala yazma yetkisini denetler.

### Yayını nasıl doğrularım?

GDP yayın kaydını okuyun ve kayıttaki doğrulanmış uzak HEAD’i hedef commit ile karşılaştırın.

## Cloudflare — sağlayıcı

GDP’de Cloudflare erişimi ve onayları.

### GDP ile hangi Cloudflare ürünlerini kullanabilirim?

Entegrasyon Pages, D1, Workers, R2, KV ve belirli alan, DNS, önbellek, güvenlik ve analiz işlemlerini destekler. Kullanılabilir işlemleri bağlantı izinleriniz belirler.

### Salt okunur izinlerle bağlanabilir miyim?

Evet. İncelemek istediğiniz Cloudflare ürünleri için okuma izinlerini seçin. Sonradan değişiklik yapmanız gerekirse ilgili işlemlerin ek izinlerini inceleyip yetkilendirin.

### OAuth bağlantısının hazır olduğunu nasıl anlarım?

Tarayıcıda erişim izni verdikten sonra aynı GDP Node için bağlantı durumunu kontrol edin. Bağlantı etkinleşince o Cloudflare hesabında görmeyi beklediğiniz bir kaynağı listeleyin.

### Birden fazla Cloudflare hesabını kullanabilir miyim?

Evet. GDP Node üzerindeki bağlantıları listeleyin ve doğru hesabın bağlantı kimliğini seçin. Tek etkin Cloudflare Platform bağlantısı varsa GDP okuma işlemlerinde onu otomatik seçebilir. Değişiklik önizlemelerinde bağlantı kimliği gerekir.

### Yerel onay ne zaman gerekir?

Canlı ortam değişiklikleri GDP cihazındaki değişikliğe özel yerel SHA-256 onayına veya yapılandırdığınız Güvenli Bulut Otopilotu yetkisine uyar; yıkıcı işlemler ve apex/MX/NS DNS kayıtları her zaman açık insan onayı gerektirir.

### Önizleme Cloudflare’da değişiklik yapar mı?

Önizleme, gözden geçirilecek işlemi kaydeder. Eşleşen isteğin uygulanması ayrı bir adımdır.

### Önizlemeyi inceledikten sonra hedefi değiştirirsem ne olur?

Güncel istek için yeni bir önizleme oluşturun. Uygulama adımı, eşleşen önizlemenin istek kimliğini ve SHA-256 özetini kullanır. Yerel onay gerektiğinde onay tam olarak o değişiklik için verilir.

### İşlem yanıt vermeyi keserse neyi kontrol etmeliyim?

İlk isteğin kimliğiyle değişiklik kaydını açın, ardından hedef kaynağı yeniden okuyup Cloudflare’ın bildirdiği duruma bakın. Yeni istek göndermeden önce iki sonucu birlikte değerlendirip yapılacak iş kalıp kalmadığını belirleyin.

### Önbelleği belirli adresler için temizleyebilir miyim?

Evet. Cloudflare alanını ve temizlemek istediğiniz tam URL’leri vererek önizleme oluşturun. İsteği uygulamadan önce adres listesini kontrol edin.

## Ollama Inc. — sağlayıcı

Ollama’yı GDP üzerinden kullanma.

### GDP hangi Ollama kurulumunu kullanır?

GDP, seçtiğiniz cihazdaki yerel hizmeti kullanır. Kurulu modelleri kontrol etmek ve çıkarım modunu seçmek için Ollama rehberini açın.

### Tek bir modelle nasıl başlarım?

Kurulu modelleri listeleyin, tam etiketi seçin ve onaylı bir depoda küçük bir istek deneyin.

## Blender Foundation — sağlayıcı

Blender’ı GDP üzerinden kullanma.

### GDP hangi Blender oturumunu kullanır?

Bağlı cihazı ve onaylı çalışma alanını seçin. Sahneyi incelemek ve görüntü alanını kaydetmek için Blender rehberini açın.

### Dışa aktarmadan önce neyi kontrol etmeliyim?

Dışa aktarmayı istemeden önce deneme sonucundaki çıktı yolunu, profili ve uyarıları kontrol edin.

## Wix — sağlayıcı

Wix ve GDP bağlantısı hakkında.

### Wix için GDP Desktop gerekir mi?

Wix, barındırılan GDP Geçidini ve yetkili Wix bağlantısını kullanır. Yerel cihaz isteğe bağlıdır.

### Hangi siteleri bağlayabilirim?

Wix hesabınızın izin verdiği siteleri kullanın ve hedefi site kimliğiyle seçin.

### Wix hesabıma nerede yetki veriyorum?

GDP’ye bağlı istemcinizden bağlantıyı başlatın ve Wix yetkilendirme bağlantısını tarayıcıda açın. Erişim vermeden önce Wix’te oturum açıp hesabı kontrol edin.

### Bir site neden listede görünmüyor?

Wix bağlantısının durumunu ve yetki verdiğiniz hesabı kontrol edin. Aynı hesabın siteyi Wix’te açabildiğini doğrulayın, ardından siteleri yeniden listeleyip doğru site kimliğini arayın.

### Tek bağlantıyla birden fazla sitede çalışabilir miyim?

Evet, bağlı Wix hesabı bu sitelere erişebiliyorsa çalışabilirsiniz. Site değiştirirken kimliği doğrulayın, bir değişikliği onaylamadan önce site adını kontrol edin.

### GDP’de Wix hesabını nasıl değiştiririm?

manage_wix ile mevcut Wix bağlantısını kaldırın, ardından yeni bir bağlantı başlatın. Tarayıcıda kullanmak istediğiniz Wix hesabını seçin ve yetkilendirme sonrasında site listesini kontrol edin.

## Unity — sağlayıcı

Unity uyumluluğu ve kurulum.

### GDP hangi editörü kullanır?

Projenin kayıtlı sürümüyle eşleşen desteklenen Unity 2021.3 ile Unity 6 arasındaki kurulumu keşfedin.

### Editör nerede çalışır?

Unity, kurulu olduğu bağlı GDP Desktop cihazında çalışır.

### Unity projesini seçmeden önce neyi kontrol etmeliyim?

Unity’nin kurulu olduğu GDP cihazını ve Assets ile ProjectSettings klasörlerini içeren onaylı çalışma alanını seçin. Editör projenin kök dizinini burada arar.

### Başka bilgisayardaki yapay zekâ istemcisinden kullanabilir miyim?

GDP’ye bağlı istemciden Unity’nin ve projenin bulunduğu yetkili cihazı hedefleyebilirsiniz. Cihazı çevrimiçi tutun ve başlamadan önce editör köprüsünün kullanılabilir olduğunu kontrol edin.

### Unity kuruluysa GDP neden lisans sorunu bildiriyor?

Unity’nin çalıştığı cihazda Unity Hub’ı açın. Yerel kullanıcının oturum açtığını ve etkin bir Editor lisansı bulunduğunu doğrulayın. Sonra keşfi veya editör başlatmayı yeniden deneyin.

### Editör değişikliklerine izin vermeden önce neye bakabilirim?

inspect_local_app ile kurulumu keşfedin ve seçili projeyi kontrol edin. Yetkili bir editör oturumunda salt okunur işlemlerle sahne hiyerarşisini ve tanıları da inceleyebilirsiniz.

## Epic Games — sağlayıcı

GDP ile Unreal Engine kullanımı.

### Burada hangi Epic Games ürünü destekleniyor?

Rehber, yerel Unreal Engine 5 projelerini ve Unreal Editor Python iş akışını kapsar.

### Python Editor Script Plugin ne işe yarar?

GDP’nin desteklenen editör işlemleri için kullandığı Unreal Editor Python ortamını sağlar.

### Epic Games hesabımı GDP’ye bağlamam gerekiyor mu?

Bu iş akışı, GDP Desktop üzerinden yerel Unreal Editor kurulumunu kullanır. Unreal’ın ve projenin bulunduğu yetkili cihazı seçerek başlayın.

### Cihazımda birkaç Unreal sürümü var. Hangisini seçmeliyim?

Projenin .uproject dosyasındaki motor eşlemesini kontrol edin ve keşifte listelenen kurulumlarla karşılaştırın. Projeyle eşleşen editörü açın.

### Yeni bir Unreal projesinde ilk olarak neyi kontrol edebilirim?

Seçili GDP cihazında Unreal’ı keşfedin, proje yolunu ve eklenti gereksinimlerini doğrulayın. Hedef seviye açıldığında aktör listesini ve editör tanılarını inceleyin.

### Editör betiğinin çalışmasına kim izin veriyor?

Editör betikleri yerel GDP çalışma alanı politikasına tabidir. Hangi işlemlerin kullanılabildiğini keşifle kontrol edin, betiğe izin vermeden önce hedef projeyi ve işlemin etkisini inceleyin.

## Godot Foundation — sağlayıcı

Godot Engine editörünü GDP ile kullanma.

### Hangi Godot kurulumunu kullanmalıyım?

GDP cihazında desteklenen bir Godot 4 kurulumu kullanın ve proje gereksinimleriyle eşleştirin.

### Görünür editör penceresi olmadan Godot kullanabilir miyim?

Desteklenen başsız işlemler pencere açmadan çalışır. Görünüm yakalama için grafik destekli oturum gerekir.

### Godot Foundation hesabı gerekli mi?

Godot Engine’in kurulu olduğu yetkili GDP Desktop cihazına bağlanırsınız. Editör keşfi, o cihazdaki Godot kurulumunu ve çalışma alanını kullanır.

### Bir depoda birden fazla Godot oyunu varsa hangi klasörü açmalıyım?

Çalışmak istediğiniz oyunun project.godot dosyasını bulun ve onaylı çalışma alanında o projeyi belirleyin. İnceleme sırasında doğru proje ve sahneyi seçtiğinizi doğrulayın.

### Godot elle açılıyor. GDP neden bulamıyor?

Keşfin, Godot’yu açtığınız cihazı hedeflediğini doğrulayın. Oturum istemeden önce o cihazdaki kurulu sürümü ve keşif sonucunu kontrol edin.

### Dosya yazmaya izin vermeden önce ne yapabilirim?

Keşifle editörü ve projeyi kontrol edin. Yetkili oturumda seçili sahneyi salt okunur işlemlerle inceleyin ve düğümleri, kaynakları ve tanıları gözden geçirin.

## Pages — ürün / araç

GDP’de Pages yayınları ve bağlantıları.

### Bir yayının hizmet verdiğini nasıl doğrularım?

Değişiklik kaydını okuyun ve yayını tekrar sorgulayın. Kullanıcıya sunulan sürümü doğrulamak için beklenen adresi ayrıca kontrol edin.

### D1 veritabanını Pages ile birlikte inceleyebilir miyim?

Evet. Proje incelemesine Pages proje adını ve D1 veritabanı kimliğini verin.

### Bir kaynak bağlantısını yalnızca önizleme ortamında değiştirebilir miyim?

Evet. Bağlantı değişikliğini hazırlarken önizleme ortamını seçin ve işlemden sonra aynı ortamı doğrulayın. GDP, D1, R2 ve KV bağlantılarıyla düz metin ortam değişkenlerini destekler.

### GDP, Pages gizli değişkenlerinin değerlerini gösterir mi?

Proje incelemesi, yapılandırmayı doğrulayabilmeniz için gizli değişkenlerin adlarını gösterir. Değerler Cloudflare’da gizli kalır.

### Bir yayını yeniden denemek veya geri almak için ne gerekir?

Yeniden deneme için Pages projesini ve yeniden çalıştırılacak yayın kimliğini belirtin. Geri dönüş için dönmek istediğiniz yayının kimliğini seçin. Eşleşen önizlemeyi uyguladıktan sonra hangi yayının hizmet verdiğini kontrol edin.

### GDP üzerinden özel alan adı bağlayabilir miyim?

Evet. Seçtiğiniz Pages projesine özel alan adı ekleme işlemini önizleyin. Değişikliği uyguladıktan sonra projenin alan adı listesindeki durumu ve adresin açılıp açılmadığını kontrol edin.

## D1 — ürün / araç

GDP’de D1 geçiş ve geri yükleme akışları.

### Geçiş dosyaları nereden gelir?

GDP, hedef cihazdaki onaylı bir depodan seçtiğiniz sıralı SQL dosyalarını okur.

### Geri yükleme önizlemesi neyi gösterir?

Geri yükleme uygulanmadan önce hedef veritabanını ve inceleyeceğiniz Time Travel noktasını gösterir.

### Veritabanını değiştirmeden tek bir tabloyu inceleyebilir miyim?

Evet. Veritabanı kimliğini ve tablonun tam adını belirtin. Şema incelemesiyle sütunları, dizinleri ve yabancı anahtarları görebilirsiniz.

### Hangi SQL geçişlerinin beklediğini nasıl bulurum?

Veritabanının geçiş geçmişini inceleyin. GDP’ye onaylı depoyu ve geçiş dizinini vererek kayıtlı geçişlerle SQL dosyalarını karşılaştırın.

### Belirli bir zaman için Time Travel noktası bulabilir miyim?

Evet. GDP’ye veritabanı kimliğini ve ISO 8601 biçiminde zaman damgasını verin. Cloudflare’ın döndürdüğü noktayı geri yükleme önizlemesinde kullanmadan önce kontrol edin.

### Yarıda kesilen geçişi nasıl kontrol ederim?

İlk değişiklik kaydını açın. Geçiş yarıda kaldıysa veya sonucu doğrulanamadıysa GDP’den durumu salt okunur olarak yeniden kontrol etmesini isteyin. GDP, geçiş kayıtlarını, şema öğelerinin sayısını ve Time Travel noktasını karşılaştırır.

## Workers — ürün / araç

GDP’de Worker sürümleri, rotaları ve depolaması.

### Sürüm yüklemek onu etkinleştirir mi?

GDP yükleme ve etkinleştirmeyi ayrı işlemler olarak sunar. Etkinleştirme önizlemesi yayımlanacak sürümü belirler.

### R2 ve KV’de neyi inceleyebilirim?

GDP, R2 kovalarını ve nesnelerini, KV ad alanlarını ve anahtarlarını listeleyebilir. Erişilebilecek kaynakları Cloudflare bağlantınızın kapsamı belirler.

### Worker sürümü yüklemek için ne gerekir?

GDP’ye Worker adını, onaylı depoyu, derlenmiş ESM dosyasının depo içindeki yolunu ve beklenen SHA-256 özetini verin. Yükleme önizlemesi o dosyaya bağlıdır.

### Bir rotayı hangi Worker’ın karşıladığını nasıl kontrol ederim?

Cloudflare alan kimliği için Worker rotalarını listeleyin ve eşleşen rota desenini bulun. Bağlı Worker’ın yayın bilgilerini kontrol edin, ardından hizmet veren sürümü doğrulamak için gerçek adresi sınayın.

### Bir Worker rotasını değiştirmek için ne gerekir?

Cloudflare alan kimliğini, rota desenini ve hedef Worker adını vererek değişikliği önizleyin. İşlemden sonra rota listesini ve gerçek adresi kontrol edin.

### Hangi depolama değişikliklerini önizleyebilirim?

Gerekli izinlerle R2 kovası veya KV ad alanı oluşturmayı ve belirli bir KV anahtarına yazmayı ya da onu silmeyi önizleyebilirsiniz. KV yazma işleminde geçerlilik süresi de belirtebilirsiniz.

## Google Cloud — ürün / araç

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

## Search Console — ürün / araç

Arama mülkleri, URL denetimi ve site haritaları.

### Mülküm neden görünmüyor?

GDP’nin hangi Google hesabına bağlı olduğunu ve hesabın mülkü Search Console’da görebildiğini doğrulayın.

### Hangi URL’yi denetlemeliyim?

Teşhis etmek istediğiniz tam URL’yi ve bu adresi kapsayan Search Console mülkünü kullanın.

### Google’ın seçtiği standart URL’yi görebilir miyim?

Bilgi mevcutsa URL Denetleme sonucunda Google’ın bildirdiği standart adresi okuyun.

### Raporda neden yalnızca bazı satırlar var?

Filtreleri, boyutları ve istenen satır sınırını kontrol edin. Daha odaklı inceleme için tarih veya sayfa ölçütlerini daraltın.

### GDP üzerinden site haritası gönderebilir miyim?

Evet. Tam site haritası URL’sini ve hedef mülkü önizleyin. Onaylanan isteği uygulayıp site haritası listesini tekrar kontrol edin.

## Google Analytics — ürün / araç

GA4 mülkleri, rapor kapsamı ve gerçek zamanlı veriler.

### GDP’ye hangi kimliği vermeliyim?

Raporlarını okumak istediğiniz sitenin veya uygulamanın GA4 mülk kimliğini verin.

### Yalnızca tek bir sayfanın verisini okuyabilir miyim?

Evet. Sayfa yolu filtresini kullanın ve filtrenin tam bir yolu mu yoksa bir yol grubunu mu kapsadığını doğrulayın.

### Gerçek zamanlı raporu ne zaman kullanmalıyım?

Seçili mülkteki son etkinliği gözlemlemek için kullanın. Kontrollü bir ölçüm testi buna örnektir.

### İki raporu nasıl karşılaştırırım?

Mülkü, tarihleri, sayfa filtrelerini ve metrik tanımlarını eşitleyin. Satır sınırını ve varsa örnekleme bilgisini kontrol edin.

### Bu akıştan ölçüm kurulumumu değiştirebilir miyim?

Analytics akışı rapor okur. Etiket değişiklikleri için yetkili Tag Manager çalışma alanını veya ilgili site yapılandırmasını kullanın.

## PageSpeed Insights — ürün / araç

Laboratuvar sonuçları, gerçek kullanıcı verisi ve kapsam.

### Google hesabı bağlamam gerekir mi?

PageSpeed ve CrUX akışı için herkese açık URL yeterlidir. Özel Search Console veya GA4 verisini eklemek yetkili bağlantı gerektirir.

### Lighthouse ve CrUX sonuçları neden farklı?

Lighthouse laboratuvar ölçümü yapar. CrUX mevcut gerçek kullanıcı gözlemlerini zaman içinde birleştirir.

### URL’m için neden saha verisi yok?

Sonuçtaki veri kapsamını kontrol edin. CrUX tüm kaynak için veri sunabilir veya istenen kapsam için yeterli saha verisine sahip olmayabilir.

### Mobil ve masaüstünü karşılaştırabilir miyim?

İki stratejiyi aynı URL’de çalıştırın. Karşılaştırmada cihaz türünü ve saha verisinin kapsamını gösterin.

### Performans düzeltmesini nasıl doğrularım?

Yayındaki URL’yi eşleşen laboratuvar ayarlarıyla yeniden ölçün. Saha sonuçlarını veri geldikçe takip edin.

## Tag Manager — ürün / araç

GTM hesapları, çalışma alanları ve canlı yayın.

### Hangi çalışma alanını inceliyorum?

Etiketleri incelemeden önce Google hesabını, kapsayıcı ve çalışma alanı kimliğini hedef ortamla eşleştirin.

### Tetikleyicileri ve değişkenleri listeleyebilir miyim?

Evet. Seçili çalışma alanını inceleyerek etiketleri, tetikleyicileri ve değişkenleri okuyun.

### Çalışma alanını güncellemek canlı kodu yayımlar mı?

Çalışma alanını düzenleme ve sürümü yayımlama ayrı işlemlerdir. Sürüm yayını için canlı yayın önizlemesini ve açık onayı kullanın.

### Yayın önizlemesinde neyi doğrulamalıyım?

Yayımlayacağınız kapsayıcıyı ve sürümü doğrulayın, ardından sürümün içeriğini gözden geçirin.

### Bir etkinliğin toplandığını nasıl kontrol ederim?

Etiketi kontrollü koşullarda test edin ve hedef ölçüm mülkündeki son etkinliği gözlemleyin.

## Merchant Center — ürün / araç

Merchant hesapları, ürün retleri ve katalog değişiklikleri.

### Bir ürünün neden reddedildiğini görebilir miyim?

Evet. Merchant hesabındaki ürün retlerini inceleyip Google’ın tam ürün için bildirdiği sorunu kontrol edin.

### İnceleme tüm kataloğu kapsar mı?

Sonuç belirli bir sınırla döner. Hesabın tamamıyla ilgili değerlendirme yapmadan önce kaç ürünün incelendiğine bakın.

### Ürün güncellemesinde hangi veri kaynağını kullanmalıyım?

İlgili ürünün tam Merchant API veri kaynağını kullanın ve değişiklik önizlemesinde doğrulayın.

### Bir promosyonu inceleyebilir miyim?

Hesabın erişebildiği promosyonları listeleyin. Desteklenen bir promosyon değişikliğini uygulamadan önce tam hedefiyle önizleyin.

### Üründeki sorunun giderildiğini nasıl anlarım?

Ürünü ve güncel tanı bilgilerini tekrar okuyun. İlk sorun için Google’ın bildirdiği yeni durumu gözden geçirin.

## Business Profile — ürün / araç

Konum erişimi, yorumlar ve herkese açık güncellemeler.

### Konum neden görünmüyor?

Yetkili Google hesabını, işletme kaydının erişim izinlerini ve bağlantıda İşletme Profili API erişiminin olup olmadığını kontrol edin.

### Yanıt bekleyen yorumları bulabilir miyim?

Evet. Seçili konumun yorumlarını okuyun ve yalnızca yanıtlanmamış yorumları gösteren filtreyi isteyin.

### Yanıt önizlemesi metni yayımlar mı?

Önizleme hedef yorumu ve yanıt metnini gösterir. Yayın için eşleşen onaylı isteği uygulamak gerekir.

### Çalışma saatlerini güncelleyebilir miyim?

Evet, gerekli izinlerle. Tam konumu ve yeni saatleri önizleyin, ardından güncellemeyi uygulayıp gösterilen sonucu kontrol edin.

### Yerel performansı nasıl karşılaştırırım?

Her karşılaştırmada konumu, tarih aralığını ve metrikleri eşleştirin. Google’ın döndürdüğü veri kapsamını kontrol edin.

## GitHub — ürün / araç

GDP ile GitHub yayınında inceleme ve doğrulama.

### Yalnızca birkaç dosyayı yayımlayabilir miyim?

Evet. Tam depo içi dosya yollarını veya uygulanmış GDP yamasının kimliğini vererek seçili yayın isteyin.

### GDP bir GitHub deposu oluşturabilir mi?

Desteklenen cihaz, origin uzak deposu yoksa bir uzak depo oluşturabilir. İşlem yerel yetki gerektirir ve varsayılan olarak özel GitHub deposu oluşturur.

### Daha önce yaptığım bir commit’i yayımlayabilir miyim?

Evet. Mevcut commit’i yayımlama isteğinde hedef dalı, uzak depoyu ve beklenen tam commit SHA’sını verin.

### Push’un GitHub’a ulaştığını nasıl anlarım?

Yayın kaydını inceleyin ve doğrulanan uzak HEAD’i beklenen commit ile karşılaştırın.

### İstek zaman aşımına uğrarsa ne yapayım?

Yeni istek oluşturmadan önce mevcut yayın kaydını ve uzak dalın güncel HEAD’ini kontrol edin.

## Azure Virtual Machines — ürün / araç

Azure VM hedefleri, onaylar ve yürütme kayıtları.

### Hangi VM’leri inceleyebilirim?

Yetkili Azure bağlantısına kayıtlı ve geçerli GDP oturumunda görülebilen hedefleri.

### Yürütmeyi kim onaylar?

Belirli işlemi kullanıcı onaylar. Ajan onay isteyebilir.

### Yürütmeyi nasıl doğrularım?

Yürütme kimliğiyle kayıtlı hedefi, durumu ve varsa çıktıyı okuyun.

### Sonuç hâlâ belirsizse ne yapmalıyım?

Yeniden denemeden önce mevcut yürütme kaydını kontrol edip sonucunu netleştirin.

## WSL2 — ürün / araç

Windows’ta depo kapsamlı WSL2 kontrolleri.

### WSL2 izni neleri kapsar?

Onaylı bir depo, dağıtım, root olmayan kullanıcı ve izinli işlemler.

### İzni kim yönetir?

İzni Windows GDP cihazının kullanıcısı yerelde yönetir.

### Yürütme arka ucunu nasıl doğrularım?

Sonuç kaydında host_wsl_broker_v1 bilgisini ve çıkış kodunu kontrol edin.

### Hangi betikleri kullanabilirim?

Onaylı depo içinde yer alan ve izne açıkça eklenmiş incelenmiş betikleri.

## Ollama — ürün / araç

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

## Blender — ürün / araç

Blender sahneleri, görüntü alanı kanıtı ve yerel varlık dosyaları.

### Sahne GDP cihazımda mı açılır?

Evet. GDP, seçili cihazda çalışan desteklenen Blender kurulumuna bağlanır.

### Düzenlemeden önce sahneyi kontrol edebilir miyim?

Önce sahne incelemesi ve görüntü alanı PNG’siyle hiyerarşiyi ve görünür durumu doğrulayın.

### Dosya yazmadan dışa aktarmayı önizleyebilir miyim?

Hedef yol ve profille deneme modunu kullanın. Dışa aktarmayı istemeden önce dosya bildirimini ve uyarıları inceleyin.

### Dışa aktarılan dosyalar nereye yazılır?

Onaylı çalışma alanında istekte belirtilen depo içi konuma yazılır.

### Betikten sonra görüntü alanını kaydedebilir miyim?

Yetkili betik look_after ile hemen bir görüntü alanı PNG’si isteyebilir. Kaydetmeden veya yayımlamadan önce görüntüyü ve çalışma alanı değişikliklerini kontrol edin.

## Wix Sites — ürün / araç

Yetkili Wix sitelerini inceleme ve değiştirme.

### Site incelemesi neleri okuyabilir?

Sınırlandırılmış özet, yetkili sitenin seçili sayfalarını, ürünlerini, siparişlerini ve CMS koleksiyonlarını okur.

### Önizleme sitemi yayına alır mı?

Önizleme siteyi değiştirmez. Yayın için eşleşen onay özeti ve açık yayın onayı gerekir.

### Site incelemesi kaç kayıt getirir?

İncelenen kaynak grubu başına 1 ile 25 arasında öğe isteyebilirsiniz. Özet, ilk kontrol içindir. Belirli bir koleksiyon, ürün veya siparişin ayrıntısı için ilgili kaynağı ayrıca okuyun.

### GDP, Wix Editor’da sayfa düzenimi değiştirebilir mi?

Bu bağlantı, mağaza ürünleri, CMS öğeleri ve SEO ayarları gibi belirli alanları güncelleyebilir. Görsel düzen değişikliklerini Wix Editor veya Wix Studio’da yapın.

### Bir Wix siparişinin durumunu değiştirebilir miyim?

Bu entegrasyonla siparişleri inceleyebilirsiniz. Gönderim, iade ve diğer sipariş işlemlerini Wix’in sipariş yönetimi araçlarından yapın.

### Önizlemeyi onayladıktan sonra metni değiştirirsem ne olur?

Yeni metin veya hedef için tekrar önizleme alın. Onay özeti incelediğiniz değişikliğe özeldir. Uygulama sırasında yeni önizlemenin özetini kullanın.

### Bir görseli içe aktarmak onu sayfaya yerleştirir mi?

Onaylı görsel aktarımı dosyayı Wix Media Manager’a ekler. Görseli orada kontrol edin, ardından uygun Wix iş akışıyla hedef sayfada veya içerikte kullanın.

### Yayının ziyaretçilere ulaştığını nasıl kontrol ederim?

Yayın işlemi sonuçlandıktan sonra herkese açık sayfa adresini açıp değişen içeriği kontrol edin. Onayladığınız içerikle ziyaretçilerin gördüğünü bu adres üzerinden karşılaştırın.

## Unity Editor — ürün / araç

Unity’de sahne inceleme ve derleme.

### Editör sürümü farklıysa ne olur?

Çalışmaya başlamadan önce ProjectVersion.txt sürümünü kontrol edin ve eşleşen editörü keşfedin.

### Başsız oturum görünüm yakalayabilir mi?

Görünüm yakalamak için grafik destekli bir oturum kullanın ve editörün işlemi desteklediğini kontrol edin.

### GDP’nin hangi sahneyi incelediğini nasıl anlarım?

Bir işlem yapmadan önce inceleme sonucundaki proje ve sahne yollarını kontrol edin. Benzer isimli sahneler varsa .unity dosyasının çalışma alanına göre yolunu belirtin.

### Sahne açıldığı hâlde Android derlemesi neden başarısız oluyor?

Derleme tanılarını okuyun ve Unity Hub’da kullandığınız Unity sürümü için Android Build Support’un kurulu olduğunu doğrulayın. Proje için bildirilen SDK ve NDK ayarlarını da kontrol edin.

### Uzun süren derlemeyi yeniden başlatmadan nasıl takip ederim?

Eşzamansız Unity derlemesinin döndürdüğü build_id değerini saklayın. Bu kimlikle ilerlemeyi, Console kayıtlarını ve hazır olduğunda doğrulanmış çıktı özetini kontrol edin.

### İçe aktarma sonrası glTF veya GLB varlığı görünmüyorsa neyi kontrol etmeliyim?

İçe aktarma uyarılarını okuyun ve projede glTFast gibi uyumlu bir glTF içe aktarıcısı olup olmadığını kontrol edin. Unity’nin standart model içe aktarıcısını kullanacaksanız varlığı FBX olarak dışa aktarabilirsiniz.

### Sahne değişikliği ne zaman diske yazılır?

Bir editör işlemi açık sahneyi değiştirebilir. İşlem sonucunu okuyun, sahneyi Unity’de kontrol edin ve değişiklikleri sahne dosyasında saklamak istediğinizde onaylı kaydetme işlemini kullanın.

### GDP, Unity projemdeki mevcut testleri çalıştırabilir mi?

Unity test işlemi, projede Unity Test Framework paketini gerektirir. Paketi ve istediğiniz test modunu kontrol edin, ardından test sonucunu ve Console hatalarını inceleyin.

## Unreal Engine — ürün / araç

Unreal Editor proje ve seviye iş akışları.

### Hangi proje yolunu seçmeliyim?

Hedef .uproject dosyasını içeren onaylı çalışma alanını seçin. Birden fazla proje varsa doğru hedefi doğrulayın.

### Bu özellik paketlenmiş Unreal oyununda çalışır mı?

Entegrasyon editörün Python ortamını kullanır. Bu iş akışlarını Unreal Editor üzerinden yürütün.

### Python eklentisi etkin. Köprü neden hâlâ başlatılamıyor?

Eklentiyi açtığınız projenin içinde kontrol edin. Unreal Editor yeniden başlatma isterse editörü kapatıp açın. Keşif başarılı ama oturum açılmıyorsa aynı .uproject dosyasını açıp editör günlüğünü inceleyin.

### Başsız Unreal oturumundan görünüm görüntüsü alabilir miyim?

-nullrhi ile açılan oturum görünümün PNG görüntüsünü oluşturamaz. Görüntü için grafik arayüzlü editör oturumu açın. Aktörlerin metin özeti için salt okunur seviye incelemesini kullanın.

### İçe aktarılan varlık nereye gider?

Onaylı çalışma alanındaki kaynak dosyayı ve projenin Content Browser hedefini kontrol edin. Unreal, proje içeriğinin kökünü /Game olarak gösterir. Aktarım sonrasında dönen varlık yolunu bu klasörde doğrulayın.

### Açık seviyede nelerin bulunduğunu nasıl doğrularım?

Salt okunur sahne incelemesi çalıştırın ve aktör listesini kullanmadan önce bildirilen seviyeyi kontrol edin. Görsel bağlam gerekiyorsa aynı grafik oturumunda görünüm görüntüsü alın.

### Yönetilen Unreal oturumunu durdurmadan önce ne yapmalıyım?

Seviyede ve varlıklarda kaydedilmemiş değişiklikler olup olmadığına bakın. Saklamak istediklerinizi kaydedin. Yönetilen oturumu durdurmak editörü kapatabilir ve kaydedilmemiş çalışmayı kesintiye uğratabilir.

### Aktarılan bir varlığın kullanılabilir olduğunu nasıl doğrularım?

Dönen varlığı hedef projenin Content Browser’ında açın. Varlığı bir seviyeye yerleştirmeden önce içe aktarma uyarılarını, varlık türünü ve gerekli malzemelerin ya da bağlı kaynakların bulunduğunu kontrol edin.

## Godot Engine — ürün / araç

Godot editöründe inceleme ve proje çıktısı alma.

### Godot çıktısı almak için ne gerekiyor?

Proje dışa aktarma ön ayarını yapılandırın, eşleşen şablonları kurun ve hedef konumu onaylayın.

### Çıktı almadan sahneyi inceleyebilir miyim?

Evet. Sahne düğümlerini, kaynaklarını ve tanı bilgilerini görmek için desteklenen salt okunur incelemeyle başlayın.

### Belirli bir Godot sahnesini nasıl hedeflerim?

Onaylı projedeki hedef sahnenin yolunu verin ve sonuçta bildirilen sahneyi kontrol edin. Menü, test ve oyun sahneleri ayrı olduğunda bu kontrol doğru sahnede çalışmanızı sağlar.

### İçe aktarma önbelleğinin henüz hazır olmaması ne demek?

Godot’nun içe aktarılan kaynakları yükleyebilmek için varlıkları önce işlemesi gerekebilir. Projeyi eşleşen editörde açıp içe aktarmanın bitmesini bekleyin, ardından aynı kaynağı tekrar inceleyin.

### Sahnede GDScript sözdizimi hatası çıkarsa nereye bakmalıyım?

Projeyi Godot’da açıp tanıda belirtilen dosya ve satıra gidin. Betiği inceleyip hatayı düzeltin, ardından sahnenin yüklenebildiğini tekrar kontrol edin.

### Çıktı almak istediğim platform neden görünmüyor?

Project → Export menüsünde o platforma ait ön ayarı ve onaylı projede export_presets.cfg dosyasını kontrol edin. Kurulu dışa aktarma şablonlarının Godot sürümünüzle eşleştiğini doğrulayın.

### İçe aktarılan varlığın yolundaki res:// ne anlama geliyor?

Etkin Godot projesinin kök dizinini ifade eder. Yolu Godot’nun FileSystem panelinde açın ve seçtiğiniz projedeki doğru dosyayı gösterdiğini doğrulayın.

### Tamamlanan Godot çıktısını nasıl doğrularım?

Dışa aktarma sonucunu kontrol edin ve çıktının bulunduğu konumu açın. Ön ayarı ve beklenen dosyaları doğrulayın. Uygun test ortamınız varsa çıktıyı hedef platformda çalıştırın.

## ChatGPT — ürün / araç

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

## Codex — ürün / araç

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

## Claude — ürün / araç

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

## Claude Code — ürün / araç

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

## Gemini — ürün / araç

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

## Antigravity — ürün / araç

Antigravity IDE ve CLI’ı GDP’ye bağlama, Agora koordinasyonu, çoklu düğüm yönlendirmesi, kanıt zorunluluğu ve sağlayıcılar arası devir hakkında sorular.

### GDP, Antigravity IDE ve CLI’ı nasıl tamamlar?

Antigravity hızlı yerel ajan düzenlemesi ve terminal yürütmesi sunarken; GDP oturumlar arası Task/Lane sürekliliği, Agora çalışma alanı koordinasyonu, kanıt doğrulaması, çoklu düğüm yönlendirmesi ve kontrollü Git yayını için ortak kontrol düzlemi olur.

### Antigravity’yi GDP’ye nasıl bağlarım?

Halka açık GDP eklentisini agy plugin install https://github.com/methetech/gdp-agy ile kurup tarayıcıda OAuth (PKCE) yetkilendirmesini tamamlayın. Elle MCP kurulumu için https://mcp.methe.tech/gdp/mcp kullanılır. Hesaba bağlı süreklilik çevrimiçi cihaz olmadan çalışabilir; yerel depo işlemleri için yetkili çevrimiçi GDP Desktop veya GDP Node ve yerel politika izni gerekir.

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
