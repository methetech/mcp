# Git Diff Patcher (GDP)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp](../../en/products/product-git-diff-patcher.md)  
> **MCP `doc_id`:** `product-git-diff-patcher` · **Koleksiyon:** `products` · **Güncelleme:** 2026-12-26

Desteklenen yapay zeka istemcilerini kendi makinenizdeki kod depolarına, araçlara, terminale ve çalışma akışlarına bağlar.

---

**Yapay Zeka Destekli Yerel Çalışma Sistemi** (AKTİF · YEREL ÇALIŞTIRMA)

Desteklenen yapay zeka istemcilerini kendi makinenizdeki kod depolarına, araçlara, terminale ve çalışma akışlarına bağlar.

GDP, desteklenen yapay zeka istemcilerinin kendi makinenizdeki kod depoları, araçlar, terminal ve çalışma akışlarıyla kontrollü biçimde çalışmasını sağlar. GDP Desktop, işi sizin belirlediğiniz yerel kurallara göre yürütür.

## Öne Çıkanlar

- GDP Desktop’ta yerel çalışma
- GDP ürün kataloğunda 88+ araç
- Patch Doctor ve Doğrulama

## Çalıştırma ve Güven Sınırı Katmanları

1. **Yapay Zekâ Sağlayıcısı (Model ve Akıl Yürütme):** Kullandığınız desteklenen yapay zekâ ortamı (ChatGPT, Claude, Codex, Gemini, Antigravity veya yerel LLM). Modelin yerelde çalışması gerekmez.
2. **Yönetilen MCP Geçidi (Bağlantı ve Koordinasyon):** OAuth 2.1 kimliğini, hedef bağlamını ve sınırlandırılmış iletimi koordine eder; depo veya makine üzerinde işlem yürütmez.
3. **GDP Desktop / Node (Yerel Politika ve Çalıştırma):** Uygun işleri kendi makinenizde açık onay ve otomasyon politikanız altında (Manuel, Kapsamlı Otopilot, Hold My Beer, Acil Duraklatma) yürütür.
4. **Sizin Makineniz (Depolar, Araçlar ve İş Akışları):** Yerel Git depoları, yalıtımlı terminal, yerel uygulamalar (`local_app`), yerel LLM’ler (`local_model`) ve açıkça onaylı bulut bağlantıları.

## Operasyonel Yetenekler

- **Kod Deposu ve Çalışma Alanı Keşfi:** Canlı çalışma ağacı gerçeklerine dayalı derin keşif, toplu sınırlı okuma, arama ve yapısal diff üretimi.
- **Patch Doctor ve Kurtarma Planlaması:** Hatalı diff’leri dosyalara dokunmadan teşhis eder, reddedilen blokları onarır, açık kurtarma planları kurar ve uygulanan yama SHA-256 özetini kanıtlar.
- **Korumalı Terminal Çalıştırması:** İşletim sistemi çekirdek yalıtımı (`windows_psec_v1`, macOS Seatbelt, Linux bubblewrap) + isteğe bağlı WSL2 aracısı, canlı çıktı akışı ve deterministik çıkış makbuzları.
- **Evrensel Yerel Uygulama Köprüsü (`local_app`):** Uygulama bazlı Node güncellemesi veya üçüncü parti eklenti gerekmeden yerel masaüstü/motor uygulamalarını (ilk olarak Blender 3.x–5.x) kontrol etme.
- **Çok Düğümlü Filo ve Ajan Koordinasyonu:** Windows, macOS ve Linux cihazları arasında hedef seçimi, sağlayıcılar arası Task/Lane checkpoint devamlılığı ve `external_agent` ile yerel kodlama ajanlarını yönetme.

## Desteklenen Platformlar ve Yüzeyler

- **Windows (GDP Desktop + Node):** Microsoft Store MSIX veya `winget install 9NFZG9ZRZ1Z0` ile yerel Win32 tezgâhı (`Ana Sayfa`, `İncele`, `Ayarlar`).
- **macOS (Apple Silicon arm64):** Yerel GDP Node + Menü Çubuğu uygulaması + `gdp` CLI (`curl -fsSL https://methe.tech/gdp/downloads/macos/install.sh | bash`) ve GDP Web.
- **Linux (x86_64):** Yerel GDP Node + Sistem Tepsisi / `systemd --user` + `gdp` CLI (`curl -fsSL https://methe.tech/gdp/downloads/linux/install.sh | bash` veya `.deb`) ve GDP Web.
- **GDP Web (`https://gdp.methe.tech`):** Üç işletim sisteminde canlı farklar, depo gezgini, canlı terminal akışı, onaylar ve cihaz ayarları için tarayıcı çalışma alanı.

## %0 Komisyon Garantisi

- **Yapay zekâ aboneliğiniz sizde kalır:** Kendi ChatGPT, Claude, Codex, Gemini, Antigravity veya yerel modelinizi **%0 yapay zekâ token komisyonuyla** kullanırsınız.
- **Ücretsiz başlayın, dilediğiniz zaman yükseltin:** Free ($0/ay, 15M Gateway Token, 3 bilgisayar), Lite ($2/ay), Plus ($5/ay), Pro ($10/ay), Kurumsal (özel). Tam tablo için `gdp-pricing`.
- Fiyatlandırma: [mcp.methe.tech/gdp/fiyatlandirma](https://mcp.methe.tech/gdp/fiyatlandirma) · İndir: [mcp.methe.tech/gdp/indir](https://mcp.methe.tech/gdp/indir) · Sürüm Notları: [mcp.methe.tech/gdp/surum-notlari](https://mcp.methe.tech/gdp/surum-notlari) · Tool Atlas: `gdp-tool-atlas-overview`

## Sıkça Sorulan Sorular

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
