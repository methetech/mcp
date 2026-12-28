# SSS: GDP Platformu, MCP Geçidi, Uç Nokta, İndirme ve Fiyatlandırma

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp](../../en/faq/faq-gdp-platform.md)  
> **MCP `doc_id`:** `faq-gdp-platform` · **Koleksiyon:** `faq` · **Güncelleme:** 2026-12-26

57 adet sayfa bazlı yanıtlanmış soru (6 kaynak bölüm).

---

## GDP Ürün Özeti

Git Diff Patcher (GDP) özeti, sohbetten kopyala-yapıştır akışından farkı ve mcp.methe.tech/gdp ilişkisi.

### Git Diff Patcher (GDP) tam olarak ne yapar?

Git Diff Patcher (GDP), ChatGPT ve Claude gibi desteklenen yapay zeka istemcilerini kendi makinenizdeki kod depolarına, dosyalara, araçlara ve terminale bağlar. Yapay zeka sohbetten kırılgan kod parçası vermek yerine yerel onay kurallarınız altında çalışan yapılandırılmış yama ve doğrulama istekleri gönderir.

### GDP kullanmak ChatGPT veya Claude sohbetinden kod kopyalamaktan neden daha güvenilirdir?

Sohbetten kod kopyalamak dosya bağlamını kaçırır, büyük farklarda satır atlar ve hiçbir test doğrulaması sunmaz. GDP canlı depo durumunu okur, Patch Doctor ile atomik yama hazırlar, yerel test ve linter kontrollerini çalıştırır ve commit öncesi kanıt üretir.

### GDP kaynak kodumu uzak sunuculara yükler mi veya terminal komutlarını bulutta mı çalıştırır?

Depo düzenlemeleri, yama doğrulaması ve terminal kontrolleri Windows, macOS veya Linux üzerindeki seçili yetkili GDP Desktop ya da Node’da yerel politika altında yürütülür. https://mcp.methe.tech/gdp/mcp adresindeki GDP yürütme MCP’si kimliği ve sınırlandırılmış yönlendirmeyi koordine eder. Onaylı depo okumaları ve araç sonuçları bu hat üzerinden bağlı yapay zekâ istemcisine iletilebilir; tüm içeriğin cihazda kaldığını varsaymayın. Ayrı kamusal dokümantasyon MCP’sinin yerel yürütme yetkisi yoktur.

### GDP içindeki Patch Doctor nedir ve neden önemlidir?

Patch Doctor, bozuk diff parçalarını uygulama öncesinde teşhis eder ve uygun hunk’lar için sınırlı onarım veya kurtarma önerir. Yerel uygulama ve doğrulama kayıtları ile gerçek çalışma ağacını ayrıca kontrol edin; ön kontrol başarı garantisi değildir.

### GDP, OpenAI veya Anthropic aboneliğimi içerir mi veya token komisyonu alır mı?

Hayır. GDP model erişimini yeniden satmaz ve token komisyonu eklemez. Yerel GDP ücretsiz ($0/ay) başlar; isteğe bağlı Lite ($2/ay), Plus ($5/ay) ve Pro ($10/ay) planları yalnızca yönetilen Gateway kapasitesini, bağlı oturum sayısını ve kuyruk önceliğini artırır.

### Bu ürün sayfası ile mcp.methe.tech/gdp arasındaki fark nedir?

Bu sayfa GDP ürününün Me the Tech portföyündeki özetidir. Teknik çalışma alanı olan mcp.methe.tech/gdp adresinde ise etkileşimli Tool Atlas, kurulum belgeleri, fiyatlandırma detayları ve canlı MCP uç noktası bulunur.

### GDP yalnızca kod yaması mı yapar?

Hayır. Yetkili rotalarda depo ve toplu bağlam okumaları, yerel kontroller, kanıt doğrulama, görsel inceleme, yerel araç köprüleri ve kapsamlandırılmış bulut işlemleri de vardır. Her yetenek için yerel politika, bağlantı ve onay geçerlidir. Güncel rehberler: https://methe.tech/yardim/.

## GDP Teknik Platform

GDP Desktop, Cursor/Claude Code farkı, Windows çalışma zamanı, politika modları, Patch Doctor ve fiyatlandırma.

### Git Diff Patcher (GDP) kullanmaya başlamak için ne kurmam gerekir?

Windows’ta GDP Desktop veya desteklenen macOS ve Linux’ta yerel GDP Node kurun; macOS/Linux üzerinde görsel inceleme için GDP Web kullanın. GDP Free hesapsız yerel kullanımı destekler. Uzak yapay zekâ istemcileri yetkili GDP yürütme uç noktası https://mcp.methe.tech/gdp/mcp üzerinden bağlanır.

### GDP; Cursor, Windsurf veya Claude Code gibi araçlardan nasıl ayrılır?

Cursor, Windsurf ve Claude Code kodlamayı tek bir editöre veya CLI ajanına bağlayan geliştirme ortamlarıdır. GDP ise halihazırda kullandığınız ChatGPT veya Claude gibi istemcileri yerel onay politikaları, Patch Doctor doğrulaması ve denetlenebilir kanıt kayıtlarıyla kendi makinenizdeki depolara bağlayan yerel-öncelikli bir kontrol düzlemidir.

### GDP Desktop ve bağlı yapay zeka istemcileri hangi işletim sistemlerini destekler?

GDP; Windows 10 (derleme 19041+) ve Windows 11 için yerel GDP Desktop, macOS Apple Silicon (macOS 13+) için GDP Node ve Menü Çubuğu, Linux x86_64 için GDP Node ve sistem tepsisi sunar. macOS ve Linux’ta görsel çalışma alanı için yerel düğüm ve gdp CLI ile GDP Web kullanılır. Uzak istemciler yetkili çevrimiçi düğümleri hedefleyebilir; yetenekler platforma, çalışma zamanına ve yerel politikaya bağlıdır.

### GDP Desktop bir yapay zeka istemcisinin neleri çalıştırabileceğini nasıl sınırlar?

Yetkilendirdiğiniz her depo ve çalışma alanı GDP Desktop sınırları içinde kalır. Seçtiğiniz yürütme politikasına (Approval, Active, AFK, Custom veya Run Everything) göre işlemler ya sizden açık onay bekler ya da kesin hedef, risk, zaman aşımı ve doğrulama kontrolleriyle ilerler.

### GDP neden talep edildi, kuyruğa alındı, tamamlandı ve Git yayını durumlarını ayırır?

GDP mimarisinde bir işlemin kuyruğa alınması veya iletilmesi kodun güvenle düzenlendiği anlamına gelmez. Her işlem yerel doğrulama kanıtlarıyla kaydedilir; Git commit ve push yayını ise ayrıca talep edilen bağımsız bir adımdır.

### Patch Doctor standart git apply komutundan nasıl ayrılır?

Standart git apply küçük satır kaymalarında veya bozuk diff bloklarında aniden hata verir ve kurtarma yolu sunmaz. Patch Doctor yazma öncesi parça uyumsuzluklarını teşhis eder, yama onarımı ve geri alma planlaması yapar, ardından kararlılığı doğrular.

### GDP birden fazla kod deposu veya birden fazla Windows bilgisayarla çalışabilir mi?

Evet. Birden çok depoyu yerelde yetkilendirebilir ve birden fazla GDP Desktop cihazını tarayıcı yetkilendirmesiyle Me the Tech hesabınıza bağlayabilirsiniz. İstemcide araç çalıştırmadan önce kesin cihaz ve çalışma alanı seçilir; hesaba bağlı planlar kayıtlı ve eşzamanlı bağlı bilgisayar sayısı, hesap geneli aktif iş kapasitesi ve kuyruk önceliği bakımından farklılaşır. Güncel limitler için Fiyatlandırma sayfasına bakın.

### Yapay zeka istemcisi istek gönderdiğinde Windows bilgisayarım kapalıysa ne olur?

GDP Desktop çevrimdışıyken uzak geçit yerel dosya değişikliği yapamaz. İşlem türüne göre düğümün erişilemez olduğu veya isteğin beklemede kaldığı açıkça bildirilir; asla sahte tamamlandı bilgisi dönülmez.

### GDP hangi yapay zeka ortamları ve kodlama ajanlarıyla çalışır?

GDP; OpenAI (canlı eklenti veya özel MCP ile ChatGPT ve Codex), Anthropic (Claude ve Claude Code) ve Google (Gemini ve Antigravity) ekosistemleriyle çift yönlü çalışır. Bir sağlayıcıda başlattığınız görevi yapısal Task ve Lane checkpoint’leriyle koruyup yerel GDP Desktop politikanız altında başka bir ortamda sürdürebilirsiniz.

### GDP bağlı bulut hizmetlerini ve yerel yaratıcı motorları inceleyip yönetebilir mi?

Etkin katalog ve kapsamlı sağlayıcı yetkisi izin verdiğinde GDP, türlendirilmiş Cloudflare D1/Pages, Workers/KV/R2 ve DNS/Edge araçları, Google web ölçüm ve ticaret araçları, Wix, yetkili Google Cloud Compute Engine/guest işlemleri, Azure VM yürütmesi ve Blender/Unity/Unreal/Godot araçları sunar. Salt okunur keşif ve https://methe.tech/yardim/ adresindeki kaynakları incelenmiş rehberlerle başlayın. Bağlantı veya önizleme harici etki uygulama yetkisi değildir; eşleşen kayıt ve gerçek durumu doğrulayın.

### GDP’yi Antigravity’ye nasıl kurabilirim?

Bağımsız dağıtılan eklentiyi agy plugin install https://github.com/methetech/gdp-agy komutuyla kurun ve tarayıcı OAuth akışını tamamlayın. https://methe.tech/yardim/gdp/antigravity-gdp-baglantisi/ rehberine bakın. GitHub dağıtımı Google onayı anlamına gelmez.

### GDP Cloud fiyatlandırması mevcut yapay zeka aboneliğimle birlikte nasıl çalışır?

Kendi yapay zeka aboneliğiniz sizde kalır ve token komisyonu yoktur. Free ($0/ay) yerel GDP Desktop kullanımını sunar. Hesaba bağlı kullanımda planlar paylaşılan aylık Gateway Token bütçesi, kayıtlı ve bağlı bilgisayarlar, aktif iş kapasitesi ve kuyruk önceliği bakımından farklılaşır. Güncel değerler için Fiyatlandırma sayfasına bakın.

### GDP’de araç görünürlüğü o aracın çalışacağını garanti eder mi?

Hayır. Etkin hesap, düğüm, rota, derleyici, politika, sağlayıcı ve onay önkoşullarını inspect_server, inspect_tool ve inspect_authority ile inceleyin. https://methe.tech/yardim/gdp/mcp-kimlik-ve-yetki-teshisi/

### GDP birden çok depodan toplu bağlam okuyabilir mi?

Evet, yetkili depo kimliklerine bağlı read_files, read_context ve sınırlı salt okunur execute_plan/scout_read_batch iş akışlarıyla. Kısmi çıktıyı tam kanıt saymayın. https://methe.tech/yardim/gdp/sinirli-depo-baglami-toplama/

### Bir yama veya komut gerçekten tamamlandı mı, sonucu belirsizse ne yapmalıyım?

Kesin işlem ve kontrol kayıtlarını inspect_operation, verify_operation ve prove_patch ile değerlendirin. Zaman aşımı otomatik yeniden deneme gerekçesi değildir; build_recovery_plan ve semantic_idempotency_check ile kanıtı inceleyin. https://methe.tech/yardim/gdp/belirsiz-gdp-islemlerini-kurtarma/

### GDP Google Cloud VM’lerini inceleyip yönetebilir mi?

Uygun yetkili düğüm ve açıkça kapsamlanmış bağlantıda Google Cloud Compute Engine envanteri, VM durum değişiklikleri ve desteklenen guest işleri için inspect_cloud ve change_cloud sözleşmelerini inceleyin. Yerel onay ve sonuç doğrulaması gerekir. https://methe.tech/yardim/gdp/google-cloud-compute-inceleme-ve-yonetim/

### GDP görselleri ve ekran görüntülerini karşılaştırabilir mi?

Desteklenen rotada read_image_region, compare_images ve capture_page_image gibi görsel okuma araçları vardır. Görsel dönüşümü veya uygulama kuyruğu ayrı yetkidir; katalog görünürlüğü yürütme garantisi değildir. https://methe.tech/yardim/gdp/gorselleri-ve-yerel-onizleme-sayfalarini-inceleme/

### GDP ekip koordinasyonu ve kanıta dayalı yayın taslağı hazırlayabilir mi?

Desteklenen rotada Agora görev koordinasyonu, tartışmalar, Chronicle ve Newsroom/Wire taslakları kullanılabilir. Taslak veya kayıt harici yayın değildir; ayrı yayın onayı gerekir. https://methe.tech/yardim/gdp/kanita-dayali-yayin-taslaklari-hazirlama/

## MCP Geçidi

mcp.methe.tech barındırılan MCP Geçidi, yerel stdio MCP farkı, OAuth güvenliği ve yönlendirme mimarisi.

### mcp.methe.tech Me the Tech ekosisteminde tam olarak ne görev üstlenir?

Kök https://mcp.methe.tech kimlik doğrulaması gerektirmeyen salt okunur kamusal dokümantasyon MCP'sidir. Ayrı https://mcp.methe.tech/gdp/mcp uç noktası OAuth ile doğrulanan GDP yürütme geçididir. Yalnızca yetkili GDP yürütme istekleri onaylı cihaz ve çalışma alanlarına yerel politika altında yönlendirilir.

### mcp.methe.tech gibi barındırılan bir MCP Geçidi yerel stdio MCP sunucusundan nasıl ayrılır?

Yerel stdio MCP sunucuları yalnızca aynı bilgisayar üzerinde çalışan ve yerel alt süreç başlatabilen istemcilerle çalışır. Barındırılan uzak MCP Geçidi ise ChatGPT veya Claude uzak bağlayıcısı gibi bulut istemcilerinin HTTPS ve OAuth üzerinden güvenle bağlanıp yerel işi GDP Desktop düğümüne aktarmasını sağlar.

### Bir yapay zeka istemcisini mcp.methe.tech adresine bağlamak tüm bilgisayarımı açar mı?

Hayır. mcp.methe.tech Gateway bilgisayarınızın yerini almaz ve sınırsız dosya sistemi, terminal veya Git yetkisi vermez. Yerel işlemler yalnızca GDP Desktop cihazınız bağlı olduğunda, ilgili çalışma alanı yetkilendirildiğinde ve yerel politikanız izin verdiğinde çalışır.

### Şu anda mcp.methe.tech ile hangi yapay zeka istemcileri çalışır?

GDP sağlayıcıdan bağımsızdır: uyumlu uzak MCP istemcileri OAuth ile aynı https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır. ChatGPT ve Claude yalnızca örnektir. İstemcinizin uzak MCP ve yetkilendirme akışını desteklemesi gerekir; kendi kurulum talimatlarını izleyin.

### mcp.methe.tech üzerinde OAuth oturumları ve erişim anahtarları nasıl korunur?

GDP yürütme uç noktası /gdp/mcp, Desktop veya hesaba bağlı yetki için tarayıcı tabanlı OAuth kullanır. Erişim anahtarlarını URL’ye veya sohbete yazmayın. Kök kamusal dokümantasyon uç noktası OAuth veya hesap gerektirmez; hesap, cihaz veya yerel yürütme erişimi vermez.

### mcp.methe.tech birden fazla bilgisayar veya çalışma alanı arasında yönlendirme yapabilir mi?

Evet. Hesabınıza birden fazla GDP Desktop cihazı veya çalışma alanı bağlıysa istemcinizde hedef cihaz ve çalışma alanı açıkça seçilir; istekler yanlış makineye gitmez.

### Gateway düşük gecikmeli iletim ile dayanıklı kuyruk dengesini nasıl yönetir?

Uygun yerel GDP düğümü müsait kapasiteye sahipken hızlı hedefli iletim, düğüm meşgul veya çevrimdışı olduğunda ise dayanıklı kuyruk ve yoklama devreye girer. Kuyruğa alınmış bir iş asla tamamlanmış kanıt sayılmaz.

### mcp.methe.tech üzerinde bugün canlı olan nedir, planlanan nedir?

Halka açık Docs MCP ve kimlik doğrulamalı GDP Execution MCP ayrı yayın yüzeyleridir. Kök adres yalnızca kamusal dokümantasyon, /gdp/mcp ise yetkili GDP yürütme araçlarını sunar. Diğer entegrasyonlar bağımsız doğrulanmış yayın durumlarıyla belirtilmelidir.

### GDP düğümü çevrimdışıysa veya araç bu rotada yürütülemiyorsa ne olur?

Hesaba bağlı kataloğun görülebilmesi düğüm erişimi veya yürütme yetkisi anlamına gelmez. Sıraya alınma da tamamlanma değildir. inspect_server, inspect_authority ve inspect_tool ile kesin rota ve önkoşulları inceleyin; sonuç belirsizse aynı işlemi yeniden göndermeyin.

## MCP Uç Noktası (/gdp/mcp)

Uyumlu yapay zeka istemcilerini ortak GDP MCP uç noktasına bağlama, OAuth sorun giderme, araç keşfi ve protokol güvenliği.

### Yapay zeka istemcimi GDP MCP uç noktasına nasıl bağlarım?

Uyumlu yapay zeka istemcinizin uzak MCP ayarlarına https://mcp.methe.tech/gdp/mcp adresini ekleyin ve tarayıcıdaki yetkilendirmeyi izleyin. Continue in GDP Desktop sunuluyorsa kurulu uygulamada yetkilendirmeyi tamamlayın; hesaba bağlı erişimde Desktop’a bağladığınız hesabı kullanın. Uyumlu tüm istemciler aynı uç noktayı kullanır. Erişim anahtarlarını URL’ye veya sohbete yazmayın.

### ChatGPT ile Claude / Claude Desktop bağlantısı arasında nasıl bir fark vardır?

ChatGPT kendi uzak MCP bağlayıcı ayarlarını, Claude ve Claude Desktop ise Anthropic uzak MCP bağlayıcı akışını kullanır. Her ikisi de aynı https://mcp.methe.tech/gdp/mcp uç noktasını, tarayıcıdaki yetkilendirmeyi ve yerel GDP Desktop politika sınırını kullanır. İstemciye özel kurulum ve sunulan yetkilendirme seçenekleri farklı olabilir.

### /gdp/mcp adresini tarayıcıda açınca neden JSON-RPC yerine bilgi sayfası görünüyor?

/gdp/mcp uç noktası HTTP metoduna ve Accept başlığına göre içerik sunar. Tarayıcı GET istekleri okunabilir bağlantı belgelerini döner; MCP istemcilerinin gönderdiği POST JSON-RPC istekleri ise canlı protokol çalışma zamanına ulaşır.

### Bağlı istemcim neden Tool Atlas sayfasındaki tüm araçları listelemiyor?

Tool Atlas genel GDP ürün kataloğudur. OAuth sonrasında canlı MCP keşfiyle yetkili oturumunuz, kullanılabilir GDP Desktop cihazınız ve seçili çalışma alanınız için sunulan araçları görün. Bir aracın görünmesi yürütme izni garantisi değildir.

### OAuth tamamlandığı halde depo araçları görünmüyor veya çalışmıyorsa neyi kontrol etmeliyim?

GDP Desktop’ın çalıştığını, sunulan yetkilendirme akışının tamamlandığını, hedef deponun onaylandığını ve istemcide doğru cihaz ile çalışma alanının seçildiğini doğrulayın. Bağlı hesabı yalnızca hesaba bağlı erişimde kontrol edin. Araçlar eksikse keşfi yenileyin.

### Yama isteğim neden hemen uygulanmak yerine kuyrukta görünüyor?

Kuyruk durumu yerel iletim veya yürütme kanıtı değildir. İstek paylaşılan kapasiteyi, yönlendirmeyi, cihazın kullanılabilirliğini, yerel onayı ya da önceki çakışan işlemi bekleyebilir. Yeniden denemeden önce tam işlem durumunu ve GDP Desktop gelen kutusunu inceleyin.

### MCP istemcisinde süresi dolan OAuth oturumunu veya 401 hatasını nasıl düzeltirim?

İstemci ayarlarınızdan uzak MCP bağlayıcısını kaldırıp yeniden yetkilendirin; böylece taze bir OAuth belirteci temiz biçimde alınır. Eski token kopyalamayın ve uç nokta URL adresine parametre eklemeyin.

### /gdp/mcp uç noktası yerel dosya sistemime sınırsız erişim kazanır mı?

Hayır. Barındırılan uç nokta yalnızca kimlik doğrulama, araç keşfi ve sınırlandırılmış yönlendirmeyi yürütür. Dosya okuma, yama uygulama, terminal çalıştırma ve Git yayını tamamen GDP Desktop yerel sınırları altındadır.

## GDP İndirme ve Kurulum

Windows için GDP Desktop kurulumu, Microsoft Store imzası, winget komutu, otomatik güncellemeler ve macOS/Linux durumu hakkında yanıtlar.

### Doğrudan Windows yükleyicisi ile Microsoft Store üzerinden indirme arasında fark var mı?

Her iki seçenek de aynı ürün için kullanılabilir imzalı Microsoft Store paketini (MetheTech.GDP, Ürün Kimliği 9NFZG9ZRZ1Z0) kurar. Doğrudan indirme, tarayıcıdan çıkmadan kurulum başlatan Microsoft’un resmi web yükleyicisini (GDP Installer.exe) indirir; Microsoft Store düğmesi ise doğrudan mağaza sayfasını açar.

### GDP Desktop imzalı mı, Windows güvenlik uyarısı gösterirse ne yapmalıyım?

GDP Desktop Microsoft Store üzerinden imzalı MSIX paketi olarak dağıtılır. Windows paket imzasını doğrular; güvenlik uyarıları cihaz ve politikaya göre değişebilir. Yayıncıyı ve resmi indirme kaynağını doğrulayın; beklenmedik uyarıyı atlamayın.

### GDP Desktop uygulamasını PowerShell veya Windows Terminal üzerinden winget ile kurabilir miyim?

Evet. Windows Terminal veya PowerShell ekranında "winget install 9NFZG9ZRZ1Z0" komutunu çalıştırarak resmi Microsoft Store MSIX sürümünü doğrudan komut satırından kurabilirsiniz.

### GDP Desktop hangi Windows sürümlerinde çalışır?

GDP Desktop, 64-bit (x64) Windows 10 sürüm 2004 (derleme 19041) ve üzeri sistemlerle Windows 11 destekler. Güncel paket boyutu için İndirme sayfasına veya Microsoft Store’a bakın; web yükleyicisinin ve tam paketin boyutları farklıdır.

### Kurulumdan sonra GDP Desktop güncellemeleri nasıl alınır?

Microsoft Store imzalı MSIX güncellemelerini cihazın Store ayarlarına ve dağıtım durumuna göre yönetir. Native Windows arayüzünde Updates & Inbox → Check for Updates ile sürüm durumunu inceleyin ve sunuluyorsa Microsoft Store’u açın. Güncellemeden sonra kurulu sürümü doğrulayın.

### GDP Desktop için macOS veya Linux uygulaması çıktı mı?

Evet. GDP Node artık Windows’un yanında macOS (Apple Silicon arm64, macOS 13+) ve Linux (x86_64 .deb ve bağımsız .tar.gz) için de indirilebilir. macOS ve Linux paketleri; hafif yerel Menü Çubuğu / D-Bus sistem tepsisi, işletim sistemi Keychain / Secret Service kimlik depolaması, Seatbelt / bubblewrap çekirdek yalıtımı, gdp CLI ve GDP Web (gdp.methe.tech) kontrol arayüzünü içerir. macOS Apple Silicon sürümü şu an ad-hoc imzalı olduğundan, tarayıcı karantina uyarısıyla karşılaşmamak için tek satırlık Terminal kurulumu önerilir.

### GDP Desktop indirmek ve kullanmak için ücretli plan gerekir mi?

Hayır. GDP Desktop ücretsiz indirilir. GDP Free ($0/ay) ile yerel depo inceleme, Patch Doctor yama doğrulama ve onay politikanız altında terminal kontrolleri yapılabilir. Yerel kullanım için hesap gerekmez; hesaba bağlı güncel bağlantı limitleri için Fiyatlandırma sayfasına bakın.

## GDP Fiyatlandırma ve Planlar

GDP Cloud planları, Gateway Token, doğru plan seçimi, abonelik iptali ve iade politikası hakkında yanıtlar.

### Ücretli GDP Cloud planları OpenAI, Anthropic veya Gemini API kullanımımı kapsar mı?

Hayır. Ücretli GDP Cloud planları yapay zeka model token erişimini içermez veya yeniden satmaz. Mevcut ChatGPT, Claude veya desteklenen aboneliklerinizi doğrudan kullanırsınız; ücretli planlar yalnızca yönetilen mcp.methe.tech Gateway kapasitesini, oturum sayısını ve önceliği belirler.

### Ücretsiz ($0/ay) GDP planında neler yer alır?

GDP Free ($0/ay); kredi kartı veya aylık çağrı sayısı kotası olmadan tüm temel GDP araçlarını, kendi onay politikanız altında yerel GDP Desktop yürütmesini, 3’e kadar kayıtlı ve eşzamanlı bağlı bilgisayarı, hesap genelinde paylaşılan aylık 15.000.000 GDP Gateway Token bütçesini (yapay zeka model token’ı değildir), 1 garantili aktif işi (4’e kadar esnek) ve topluluk kuyruk önceliğini içerir.

### Free, Lite ($2), Plus ($5) ve Pro ($10) planları arasında nasıl seçim yapmalıyım?

Tüm planlar temel araç setini ve yerel güvenlik kontrollerini içerir. Başlangıç için Free ($0/ay, 15M Gateway Token, 3 bilgisayar, 1 garantili aktif iş), düzenli kullanım için Lite ($2/ay, 40M Gateway Token, 6 bilgisayar, 2 garantili aktif iş), günlük çoklu cihaz geliştirme için Plus ($5/ay, 130M Gateway Token, 12 bilgisayar, 4 garantili aktif iş), filo ölçeğinde yoğun çalışmalar için Pro ($10/ay, 280M Gateway Token, 24 bilgisayar, 8 garantili aktif iş) uygundur.

### Aylık Gateway Token, bağlı bilgisayar sayısı ve aktif iş kapasitesi neyi belirler?

GDP Gateway Token tüm bilgisayarlarınız arasında paylaşılan tek aylık kaynak bütçesidir; yapay zeka model token’ı veya araç çağrı sayacı değildir. Bağlı bilgisayar limiti (Free 3, Lite 6, Plus 12, Pro 24) aynı anda kaç makinenin çevrimiçi kalabileceğini; hesap geneli aktif iş limiti ise (1/2/4/8 garantili, 4/8/12/20 esnek) aynı anda kaç işin yürütüleceğini belirler.

### Yıllık faturalandırma aylık ödemeye göre ne kadar avantaj sağlar?

Yıllık GDP Cloud faturalandırması aylık ödemeye kıyasla 2 ay avantaj sağlar: Lite aylık $2 veya yıllık $20, Plus aylık $5 veya yıllık $50, Pro ise aylık $10 veya yıllık $100 olarak ücretlendirilir.

### GDP Cloud aboneliğimi nasıl iptal edebilir veya değiştirebilirim?

Uygun GDP Cloud aboneliklerini Me the Tech profilinizdeki faturalandırma bağlantısıyla ödeme sağlayıcısının barındırılan portalından yönetebilir veya iptal edebilirsiniz. Normal iptal gelecek yenilemeleri durdurur ve ücretli erişim dönem sonuna kadar devam eder.

### GDP Cloud için iade talepleri nasıl değerlendirilir?

Yayımlanmış İade ve İptal Politikamız kapsamında çift çekim, faturalama hatası veya Me the Tech kaynaklı çözülemeyen maddi hizmet aksaklıkları katı bir iade-yok kuralıyla reddedilmez ve somut duruma göre incelenir; normal iptal sonrası kalan süre otomatik iade edilmez.

### GDP Kurumsal (Enterprise) planı ne zaman tercih edilmelidir?

Kendi altyapısında barındırma, ayrılmış Gateway kapasitesi, özel veri saklama süreleri, ekip geneli politika yönetimi ve denetim akışları gerektiren ekipler için GDP Enterprise kapsamı en doğru seçenektir.
