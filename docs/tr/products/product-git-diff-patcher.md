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
- GDP ürün kataloğunda 106 araç
- Patch Doctor ve Doğrulama

## Çalıştırma ve Güven Sınırı Katmanları

1. **Yapay Zekâ Sağlayıcısı (Model ve Akıl Yürütme):** Kullandığınız desteklenen yapay zekâ ortamı (ChatGPT, Claude, Codex, Gemini, Antigravity veya yerel LLM). Modelin yerelde çalışması gerekmez.
2. **Yönetilen MCP Geçidi (Bağlantı ve Koordinasyon):** OAuth 2.1 kimliğini, hedef bağlamını ve sınırlandırılmış iletimi koordine eder; depo veya makine üzerinde işlem yürütmez.
3. **GDP Desktop / Node (Yerel Politika ve Çalıştırma):** Uygun işleri kendi makinenizde açık onay ve otomasyon politikanız altında (Manuel, Kapsamlı Otopilot, Hold My Beer, Acil Duraklatma) yürütür.
4. **Sizin Makineniz (Depolar, Araçlar ve İş Akışları):** Yerel Git depoları, yalıtımlı terminal, tipli yerel uygulama araçları, yerel LLM’ler (`local_model`) ve açıkça onaylı bulut bağlantıları.

## Operasyonel Yetenekler

- **Kod Deposu ve Çalışma Alanı Keşfi:** Canlı çalışma ağacı gerçeklerine dayalı derin keşif, toplu sınırlı okuma, arama ve yapısal diff üretimi.
- **Patch Doctor ve Kurtarma Planlaması:** Hatalı diff’leri dosyalara dokunmadan teşhis eder, reddedilen blokları onarır, açık kurtarma planları kurar ve uygulanan yama SHA-256 özetini kanıtlar.
- **Korumalı Terminal Çalıştırması:** İşletim sistemi çekirdek yalıtımı (`windows_psec_v1`, macOS Seatbelt, Linux bubblewrap) + isteğe bağlı WSL2 aracısı, canlı çıktı akışı ve deterministik çıkış makbuzları.
- **Tipli Yerel Uygulama Köprüsü:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets` ve `run_local_app_script` ile Blender, Unity, Unreal Engine ve Godot keşfi ve incelemesi. İşlem öncesi seçili uygulamayı, profili, çalışma zamanını ve yerel izinleri doğrulayın.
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

Depo düzenlemeleri, yama doğrulaması ve terminal kontrolleri Windows, macOS veya Linux üzerindeki seçili yetkili GDP Desktop ya da Node’da yerel politika altında yürütülür. https://mcp.methe.tech/gdp/mcp adresindeki GDP yürütme MCP’si kimliği ve sınırlandırılmış yönlendirmeyi koordine eder. Onaylı depo okumaları ve araç sonuçları bu hat üzerinden bağlı yapay zekâ istemcisine iletilebilir; tüm içeriğin cihazda kaldığını varsaymayın. Ayrı kamusal dokümantasyon MCP’sinin yerel yürütme yetkisi yoktur.

### GDP içindeki Patch Doctor nedir ve neden önemlidir?

Patch Doctor, bozuk diff parçalarını uygulama öncesinde teşhis eder ve uygun hunk’lar için sınırlı onarım veya kurtarma önerir. Yerel uygulama ve doğrulama kayıtları ile gerçek çalışma ağacını ayrıca kontrol edin; ön kontrol başarı garantisi değildir.

### GDP, OpenAI veya Anthropic aboneliğimi içerir mi veya token komisyonu alır mı?

Hayır. GDP model erişimini yeniden satmaz ve token komisyonu eklemez. Yerel GDP ücretsiz ($0/ay) başlar; isteğe bağlı Lite ($2/ay), Plus ($5/ay) ve Pro ($10/ay) planları yalnızca yönetilen Gateway kapasitesini, bağlı oturum sayısını ve kuyruk önceliğini artırır.

### Bu ürün sayfası ile mcp.methe.tech/gdp arasındaki fark nedir?

Bu sayfa GDP ürününün Me the Tech portföyündeki özetidir. Teknik çalışma alanı olan mcp.methe.tech/gdp adresinde ise etkileşimli Tool Atlas, kurulum belgeleri, fiyatlandırma detayları ve canlı MCP uç noktası bulunur.

### GDP yalnızca kod yaması mı yapar?

Hayır. Yetkili rotalarda depo ve toplu bağlam okumaları, yerel kontroller, kanıt doğrulama, görsel inceleme, yerel araç köprüleri ve kapsamlandırılmış bulut işlemleri de vardır. Her yetenek için yerel politika, bağlantı ve onay geçerlidir. Güncel rehberler: https://methe.tech/yardim/.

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
