# SSS: GDP Platformu, MCP Geçidi, Uç Nokta, İndirme ve Fiyatlandırma

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp](../../en/faq/faq-gdp-platform.md)  
> **MCP `doc_id`:** `faq-gdp-platform` · **Koleksiyon:** `faq` · **Güncelleme:** 2026-12-26

47 adet sayfa bazlı yanıtlanmış soru (6 kaynak bölüm).

---

## GDP Ürün Özeti

Git Diff Patcher (GDP) özeti, sohbetten kopyala-yapıştır akışından farkı ve mcp.methe.tech/gdp ilişkisi.

### Git Diff Patcher (GDP) tam olarak ne yapar?

Git Diff Patcher (GDP), ChatGPT ve Claude gibi desteklenen yapay zeka istemcilerini kendi makinenizdeki kod depolarına, dosyalara, araçlara ve terminale bağlar. Yapay zeka sohbetten kırılgan kod parçası vermek yerine yerel onay kurallarınız altında çalışan yapılandırılmış yama ve doğrulama istekleri gönderir.

### GDP kullanmak ChatGPT veya Claude sohbetinden kod kopyalamaktan neden daha güvenilirdir?

Sohbetten kod kopyalamak dosya bağlamını kaçırır, büyük farklarda satır atlar ve hiçbir test doğrulaması sunmaz. GDP canlı depo durumunu okur, Patch Doctor ile atomik yama hazırlar, yerel test ve linter kontrollerini çalıştırır ve commit öncesi kanıt üretir.

### GDP kaynak kodumu uzak sunuculara yükler mi veya terminal komutlarını bulutta mı çalıştırır?

Hayır. GDP Desktop depo düzenlemelerini, yama kontrollerini ve terminal komutlarını kendi Windows makinenizde seçtiğiniz onay politikası altında yürütür. Barındırılan mcp.methe.tech Gateway yalnızca OAuth kimliği ve sınırlandırılmış yönlendirmeyi üstlenir.

### GDP içindeki Patch Doctor nedir ve neden önemlidir?

Patch Doctor, dosyalar değiştirilmeden önce bozuk diff parçalarını teşhis eder, reddedilen blokları onarır ve kurtarma planı oluşturur. Otomatik yerel doğrulama adımlarıyla birlikte çalışma ağacına yarım veya bozuk kod yazılmasını engeller.

### GDP, OpenAI veya Anthropic aboneliğimi içerir mi veya token komisyonu alır mı?

Hayır. GDP model erişimini yeniden satmaz ve token komisyonu eklemez. Yerel GDP ücretsiz ($0/ay) başlar; isteğe bağlı Lite ($2/ay), Plus ($5/ay) ve Pro ($10/ay) planları yalnızca yönetilen Gateway kapasitesini, bağlı oturum sayısını ve kuyruk önceliğini artırır.

### Bu ürün sayfası ile mcp.methe.tech/gdp arasındaki fark nedir?

Bu sayfa GDP ürününün Me the Tech portföyündeki özetidir. Teknik çalışma alanı olan mcp.methe.tech/gdp adresinde ise etkileşimli Tool Atlas, kurulum belgeleri, fiyatlandırma detayları ve canlı MCP uç noktası bulunur.

## GDP Teknik Platform

GDP Desktop, Cursor/Claude Code farkı, Windows çalışma zamanı, politika modları, Patch Doctor ve fiyatlandırma.

### Git Diff Patcher (GDP) kullanmaya başlamak için ne kurmam gerekir?

Yerel depo, yama ve terminal işlerini kendi politikanız altında yürütmek için Windows’a GDP Desktop kurun. Hesapsız yerel kullanım için GDP Free ile başlayın. Uyumlu uzak yapay zeka istemcilerini mcp.methe.tech üzerinden bağlamak için sunulan Desktop yetkilendirme veya hesaba bağlı bağlantı akışını izleyin.

### GDP; Cursor, Windsurf veya Claude Code gibi araçlardan nasıl ayrılır?

Cursor, Windsurf ve Claude Code kodlamayı tek bir editöre veya CLI ajanına bağlayan geliştirme ortamlarıdır. GDP ise halihazırda kullandığınız ChatGPT veya Claude gibi istemcileri yerel onay politikaları, Patch Doctor doğrulaması ve denetlenebilir kanıt kayıtlarıyla kendi makinenizdeki depolara bağlayan yerel-öncelikli bir kontrol düzlemidir.

### GDP Desktop ve bağlı yapay zeka istemcileri hangi işletim sistemlerini destekler?

GDP Desktop yerel depo yürütme ve politika uygulaması için şu anda Windows ortamını hedefler. Hedef çalışma alanı için bağlı bir Windows GDP Desktop düğümü çevrimiçi olduğu sürece ChatGPT veya Claude gibi uzak istemcilerden herhangi bir işletim sisteminden yetkili istek gönderebilirsiniz.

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

### GDP Cloud fiyatlandırması mevcut yapay zeka aboneliğimle birlikte nasıl çalışır?

Kendi yapay zeka aboneliğiniz sizde kalır ve token komisyonu yoktur. Free ($0/ay) yerel GDP Desktop kullanımını sunar. Hesaba bağlı kullanımda planlar paylaşılan aylık Gateway Token bütçesi, kayıtlı ve bağlı bilgisayarlar, aktif iş kapasitesi ve kuyruk önceliği bakımından farklılaşır. Güncel değerler için Fiyatlandırma sayfasına bakın.

## MCP Geçidi

mcp.methe.tech barındırılan MCP Geçidi, yerel stdio MCP farkı, OAuth güvenliği ve yönlendirme mimarisi.

### mcp.methe.tech Me the Tech ekosisteminde tam olarak ne görev üstlenir?

mcp.methe.tech, Me the Tech ürünlerinin barındırılan Model Context Protocol (MCP) Geçidi ve koordinasyon yüzeyidir. Desteklenen yapay zeka istemcilerini OAuth ile doğrular, yetkili çalışma alanlarını çözümler ve yerel makine işini kendisi yürütmeden araç çağrılarını doğru hedefe yönlendirir.

### mcp.methe.tech gibi barındırılan bir MCP Geçidi yerel stdio MCP sunucusundan nasıl ayrılır?

Yerel stdio MCP sunucuları yalnızca aynı bilgisayar üzerinde çalışan ve yerel alt süreç başlatabilen istemcilerle çalışır. Barındırılan uzak MCP Geçidi ise ChatGPT veya Claude uzak bağlayıcısı gibi bulut istemcilerinin HTTPS ve OAuth üzerinden güvenle bağlanıp yerel işi GDP Desktop düğümüne aktarmasını sağlar.

### Bir yapay zeka istemcisini mcp.methe.tech adresine bağlamak tüm bilgisayarımı açar mı?

Hayır. mcp.methe.tech Gateway bilgisayarınızın yerini almaz ve sınırsız dosya sistemi, terminal veya Git yetkisi vermez. Yerel işlemler yalnızca GDP Desktop cihazınız bağlı olduğunda, ilgili çalışma alanı yetkilendirildiğinde ve yerel politikanız izin verdiğinde çalışır.

### Şu anda mcp.methe.tech ile hangi yapay zeka istemcileri çalışır?

GDP sağlayıcıdan bağımsızdır: uyumlu uzak MCP istemcileri OAuth ile aynı https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır. ChatGPT ve Claude yalnızca örnektir. İstemcinizin uzak MCP ve yetkilendirme akışını desteklemesi gerekir; kendi kurulum talimatlarını izleyin.

### mcp.methe.tech üzerinde OAuth oturumları ve erişim anahtarları nasıl korunur?

Yetkilendirme tarayıcı tabanlı OAuth ile sunulan Desktop veya hesaba bağlı bağlantı akışından tamamlanır. Erişim anahtarlarını URL’ye ya da sohbete yazmayın. Her oturum izinli araçlarla sınırlıdır; hesaba bağlı oturumları hesap ayarlarından yönetebilirsiniz.

### mcp.methe.tech birden fazla bilgisayar veya çalışma alanı arasında yönlendirme yapabilir mi?

Evet. Hesabınıza birden fazla GDP Desktop cihazı veya çalışma alanı bağlıysa istemcinizde hedef cihaz ve çalışma alanı açıkça seçilir; istekler yanlış makineye gitmez.

### Gateway düşük gecikmeli iletim ile dayanıklı kuyruk dengesini nasıl yönetir?

Uygun yerel GDP düğümü müsait kapasiteye sahipken hızlı hedefli iletim, düğüm meşgul veya çevrimdışı olduğunda ise dayanıklı kuyruk ve yoklama devreye girer. Kuyruğa alınmış bir iş asla tamamlanmış kanıt sayılmaz.

### mcp.methe.tech üzerinde bugün canlı olan nedir, planlanan nedir?

Git Diff Patcher (GDP) ve canlı üretim MCP uç noktası (/gdp/mcp) bugün aktiftir. Ekosistemdeki diğer bağlayıcılar canlı doğrulama ile yayınlanana kadar açıkça planlanan olarak işaretlenir.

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
