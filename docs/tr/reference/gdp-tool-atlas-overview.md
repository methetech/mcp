# GDP Tool Atlas — 108 Araç ve İş Akışı Reçeteleri

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tool-atlas-overview.md)  
> **MCP `doc_id`:** `gdp-tool-atlas-overview` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

108 GDP MCP aracının tam grup dizini ve 6 çekirdek mühendislik iş akışı reçetesi.

---

Git Diff Patcher (GDP) barındırılan MCP kontrol düzleminde tanımlı **108 yapısal aracın** (12 grup) tam kataloğu ve çok adımlı iş akışı reçeteleri.

## Katalog Kapsamı

- **Belgelenen araçlar:** 108
- **Geçmiş yerel dispatcher referans sayısı:** 88
- **Gözlemlenen hesaba özel Gateway kataloğu (30 Aralık 2026):** 108
- **Canlı MCP Uç Noktası:** `https://mcp.methe.tech/gdp/mcp`

Bu sayılar ürün kataloğu ve yayınlanmış kaynak metaverisini gösterir; her hesaba veya çalışma alanına sunulan araçlar değildir. OAuth sonrası canlı tools/list sonucunu ve yerel politikayı kontrol edin.

## İş Akışı Reçeteleri

### BİR DEPOYU ANLA
- **Araç zinciri:** `inspect_task_context` → `scout_read_batch` → `execute_plan` → `git_diff`
- **Sonuç:** Görev bağlamını tek turda kurun, toplu okuma planını doğrulayın, sınırlı kod kanıtlarını tek çağrıda toplayın ve canlı Git diff çıktısını inceleyin.

### GÜVENLİ YAMA HAZIRLA
- **Araç zinciri:** `validate_tool_call` → `doctor_patch` → `submit_patch` → `await_gdp_cycle`
- **Sonuç:** Ön koşulları doğrulayın, riskli blokları Patch Doctor ile sınayın, yapılandırılmış yamayı kontrolleriyle kuyruğa alın ve yerel ilerlemeyi bekleyin.

### DOĞRULA VE KANITLA
- **Araç zinciri:** `inspect_operation` → `build_proof_obligations` → `verify_operation` → `prove_patch`
- **Sonuç:** Kalıcı işlem günlüğünü okuyun, açık kanıt sözleşmesini dondurun, yerel kanıtlarla doğrulayın ve uygulanan yama özetini kanıtlayın.

### KOORDİNE ET VE SÜRDÜR
- **Araç zinciri:** `discover_contexts` → `inspect_workspace_coordination` → `checkpoint_context` → `inspect_workspace_chronicle`
- **Sonuç:** Aktif çalışma hatlarını bulun, ekip dosya sahipliklerini kontrol edin, temiz bir kontrol noktası kaydedin ve Chronicle günlüğünü inceleyin.

### AJANLARI ORKESTRE ET
- **Araç zinciri:** `external_agent` → `prepare_planning_roles` → `assign_worker_scope` → `audit_evidence_gaps`
- **Sonuç:** Yerel kodlama ajanı oturumlarını keşfedip yönetin, salt okunur planlama yuvaları kurun, kapsamlı iş paketi atayın ve kalan kanıt boşluklarını denetleyin.

### GÜVENLE YAYINLA
- **Araç zinciri:** `probe_git_publication_admission` → `sync_upstream` → `request_git_publication` → `inspect_git_publication`
- **Sonuç:** Yayın kabulünü sınayın, gerekirse uzak dal kaymasını güvenle eşitleyin, özet-bağlı yayın talebi açın ve kalıcı alındıyı doğrulayın.

## Araç Grupları (Detaylı Referans Dokümanları)

### DÜĞÜM, KİMLİK VE POLİTİKA (13) — `gdp-tools-target`

- `list_gdp_nodes` — Oturumdaki hesaba bağlı en fazla 100 aktif GDP Desktop cihazını, çalışma alanı kimliklerini ve çevrimiçi durumlarını listeler.
- `select_gdp_node` — Aktif MCP sohbetini hesabınıza ait kesin bir GDP Desktop cihazı ve çalışma alanına bağlar; gerektiğinde imzalı yürütme bağlamı üretir.
- `get_selected_gdp_node` — Geçerli güvenilir MCP sohbeti için kayıtlı aktif GDP düğümünü ve çalışma alanı seçimini gösterir.
- `inspect_caller_identity` — Kimliği doğrulanmış MCP istemcisinin oturum türü ve bağlantı kapsamına dair gizlilik korumalı tanılama özeti döner.
- `inspect_server` — GDP MCP sunucu kimliğini, protokol yeteneklerini, bağlı Desktop durumunu, etkin katalog özetini ve sınırlarını raporlar.
- `search_tools` — Mevcut oturuma açık olan araçları ad, açıklama veya parametre anahtar kelimelerine göre arar ve sıralar.
- `inspect_tool` — Çağırıcının listesindeki tek bir aracın tam giriş/çıkış şemasını, davranış notlarını ve erişilebilirliğini döner.
- `inspect_authority` — Tek bir araç için kurulum, görünürlük, statik politika, açık depo hazırlığı ve kullanıcı onay katmanlarını ayrı ayrı gösterir.
- `inspect_limits` — Sunucunun gizli olmayan veri boyutu sınırlarını, tarama üst limitlerini ve isteğe bağlı tek bir aracın çalışma sınıfı limitlerini döner.
- `explain_policy_decision` — Belirli bir araç isteğinin statik görünürlük, yerel düğüm politikası ve hedef depo ön koşullarını karşılayıp karşılamadığını açıklar.
- `validate_tool_call` — Önerilen bir MCP araç çağrısını JSON şemasına, katalog özetine, statik politikaya ve açık depo hedefine karşı önceden doğrular.
- `preview_tool_call` — Önerilen bir araç çağrısının etkileyeceği kapsam ve beklenen yan etkiler için deterministik statik önizleme üretir.
- `compile_invocation_plan` — En fazla 12 önerilen araç çağrısını birlikte kuru çalıştırarak adım bazlı doğrulama, önizleme, engel ve durma koşullarını döner.

### DEPO OKUMA VE TOPLU PLAN (14) — `gdp-tools-read`

- `list_repos` — GDP Desktop sekmelerinde açık olan yetkili kod depolarını ve kalıcı repo_id kimliklerini listeler.
- `repo_summary` — Seçili kod deposunun aktif dalını, HEAD commit özetini ve çalışma ağacı durumunu tek çağrıda özetler.
- `inspect_task_context` — Belirli bir yazılım görevi için Git durumunu, akıllı dosya paketi içeriklerini, kontrol/kuyruk özetlerini, runtime_policy politikasını ve sıfır yazmalı continuity_pulse ile coordination_pulse özetlerini tek seferde toplar.
- `suggest_file_pack` — Bir görev için en yüksek sinyali veren minimal depo dosya yollarını dosya içeriği aktarmadan önerir.
- `list_files` — Yetkili depodaki dosya yollarını alt klasör, desen, derinlik ve girdi sınırlarına göre listeler.
- `read_file` — Tek bir depo dosyasını isteğe bağlı satır aralığı ve bayt üst sınırıyla okur.
- `read_files` — Bilinen birden fazla depo dosyasını tek çağrıda, belirlenen bayt sınırları içinde toplu okur.
- `read_folder` — Belirli bir klasördeki izinli dosyaları ve alt dizin yapısını sınırlı bağlam paketi olarak okur.
- `read_context` — Depo veya özellik alanı için ağaç yapısı, okunabilir dosyalar ve atlanan dosya gerekçelerini içeren bağlam paketi üretir.
- `search_repo` — Yetkili depo dosyalarında en fazla beş düz metin veya düzenli ifade sorgusunu klasör ve dosya filtresiyle arar.
- `git_status` — Seçili deponun aktif dalını, HEAD commitini ve staged, unstaged ile izlenmeyen dosya durumlarını okur.
- `git_diff` — Seçili depodaki staged veya unstaged değişikliklerin birleşik Git diff çıktısını ya da kısa istatistiğini okur.
- `scout_read_batch` — 1 ila 8 salt okunur araçtan oluşan toplu bir sorgunun execute_plan ile tek seferde çalıştırılıp çalıştırılamayacağını denetler.
- `execute_plan` — Bağımsız sunulan 1 ila 8 salt okunur GDP aracını (46 desteklenen işlem) alan daraltma (project, project_items), toplulaştırma ve Hesap Modunda aynı depo içi read_only_dataflow_v1 bağlama/birleştirme yetenekleriyle tek grupta yürütür.

### GÖRSEL VARLIK VE EKRAN GÖRÜNTÜSÜ (9) — `gdp-tools-visual`

- `list_images` — Çalışma alanındaki görsel dosyalarını uzantı, en-boy oranı veya kopya durumuna göre ham bayt aktarmadan listeler.
- `inspect_image` — Depodaki bir PNG veya JPEG dosyasını doğrular; Base64 aktarmadan boyut, format, renk bilgisi ve dosya özetini döner.
- `read_image` — Seçili depodaki güvenli bir PNG veya JPEG dosyasını görsel inceleme için yerel görsel içerik olarak döner.
- `read_images` — En fazla 10 depo PNG veya JPEG dosyasını sıralı ve tek seferlik atomik bir çağrıda okur.
- `read_image_region` — Depodaki bir PNG veya JPEG görselinin belirtilen piksel bölgesini küçültmeden ham kırpma olarak döner.
- `compare_images` — Depodaki iki PNG veya JPEG görseli yeniden boyutlandırmadan karşılaştırır; piksel ve algısal fark metriklerini hesaplar.
- `capture_page_image` — Seçili GDP Desktop üzerinde izinli bir yerel loopback HTTP önizleme adresinden temiz PNG ekran görüntüsü alır.
- `transform_image_asset` — Deterministik görsel dönüştürme adımlarını (kırpma, boyutlandırma, format dönüşümü) uygulayıp GDP Desktop inceleme kaydı oluşturur.
- `submit_image_asset` — Bir görsel varlığı doğrulayıp özel GDP alanında hazırlar ve depoya alınmak üzere yerel inceleme kaydı oluşturur.

### YAMA KABULÜ VE TERMİNAL KONTROLLERİ (13) — `gdp-tools-execute`

- `submit_patch` — Eksiksiz bir birleşik diff yamasını ve yamaya özgü doğrulama komutlarını Patch Doctor ön kontrolünden geçirerek yerel inceleme kuyruğuna alır.
- `doctor_patch` — Birleşik diff yamasını kuyruğa almadan veya uygulamadan Patch Doctor ile sınayarak satır kayması veya bağlam uyuşmazlığını teşhis eder.
- `submit_reviewer_reply` — Context Export paketine gelen inceleme yanıtını ayrıştırır ve içindeki birleşik diff yamasını yerel Patch Intake kuyruğuna aktarır.
- `submit_suggested_checks` — Bağımsız terminal doğrulama komutlarını (argv dizileri halinde) sıralı veya paralel yürütme tercihiyle ve isteğe bağlı onaylı salt okunur kaynak depolarıyla yerel öneri kuyruğuna ekler.
- `list_incoming_patches` — GDP Desktop yerel inceleme kuyruğunda bekleyen yamaları ham yama metni taşımadan listeler.
- `list_suggested_checks` — Seçili depo için kuyruğa alınmış Auto-Terminal doğrulama önerilerini ayrıntılı listeler.
- `list_check_runs` — Çalıştırılan Auto-Terminal koşularını gizlilik maskeli çıktı önizlemeleri, aktif dal, HEAD ve kuyruk sayılarıyla listeler.
- `read_check_run_output` — Yerelde tamamlanmış tek bir Auto-Terminal koşusunun tam stdout, stderr, çıkış kodu ve süre kayıtlarını okur.
- `await_gdp_cycle` — Kuyruktaki bir yama, kontrol grubu veya yerel inceleme döngüsünün ilerlemesini en fazla 20 saniye boyunca bekler.
- `inspect_operation` — Tipli tek bir GDP işlem kimliğinin kalıcı günlük durumunu ve zaman çizelgesi olaylarını okur.
- `cancel_operation` — Desteklenen bekleyen bir yama önerisi veya kuyruktaki kontrol için güvenli iptal ya da manuel inceleme kilidi talep eder.
- `list_activity_feed` — Aktif depo için GDP Desktop köprüsündeki son operasyonel olay akışını listeler.
- `inspect_restart_requirements` — Değişen depo yollarını yeniden başlatma, yeniden bağlanma veya önbellek temizleme gereksinimleri açısından sınıflandırır.

### DOĞRULAMA, KANIT VE KURTARMA (10) — `gdp-tools-proof`

- `build_proof_obligations` — Kesin bir GDP işlem kimliği için kabul ölçütlerini değiştirilemez schema-v2 kanıt sözleşmesi olarak dondurur.
- `verify_operation` — Dondurulmuş bir kanıt sözleşmesini yalnızca GDP’nin kendi yerel günlük kanıtlarına göre değerlendirir.
- `verify_claim` — Yapılandırılmış bir durum iddiasının kanıtını doğrudan GDP’nin kendi işlem veya yama kayıtlarından yeniden türetir.
- `prove_patch` — Belirli bir yamayı kalıcı GDP tam uygulama alındıları ve özet-bağlı doğrulama kayıtlarıyla sınıflandırır.
- `audit_evidence_gaps` — Yapılandırılmış bir iddia için hangi GDP kanıtlarının hâlâ eksik, bayat, çelişkili veya doğrulanamaz olduğunu denetler.
- `evidence_diff` — Kaydedilmiş kanonik bir kanıt tabanını aynı sözleşme için yeniden türetilen güncel GDP kanıtıyla karşılaştırır.
- `semantic_idempotency_check` — Önceki bir MCP çağrısı ile önerilen yeni çağrıyı sabit katalog özeti altında karşılaştırarak tekrar güvenliğini ölçer.
- `inspect_uncertainty` — GDP işlem ve kanıt kayıtlarından sınırlı bir belirsizlik sicili çıkararak bilinmeyen sonuçları görünür tutar.
- `build_recovery_plan` — Kesin GDP işlem kanıtlarına ve isteğe bağlı çağrı karşılaştırmasına dayanarak yetkisiz, güvenli bir kurtarma planı üretir.
- `rehearse_failure` — Mevcut bir işlem için GDP güvenlik kapılarının ve kurtarma kurallarının standart hata senaryolarında nasıl davranacağını simüle eder.

### SÜREKLİLİK, KOORDİNASYON VE AJANLAR (15) — `gdp-tools-coordinate`

- `discover_contexts` — Tek bir depoda, birden çok repo_ids listesinde veya tüm yetkili çalışma alanlarında (scope="all_authorized") kayıtlı çalışma bağlamlarını (görevler, çalışma hatları ve son kontrol noktaları) arar ya da listeler.
- `inspect_continuity` — Seçili depodaki kalıcı Lane kaydını, aktif Segmenti, soy zincirini ve en son anlam kontrol noktasını okur.
- `resume_context` — Kalıcı bir GDP çalışma hattını yeni bir yapay zeka sohbetinde kaldığı yerden sürdürür, add_repo_ids ile eşlikçi depolar bağlar veya çok depolu yeni bir hat başlatır.
- `checkpoint_context` — Aktif çalışma hattında hedef, kararlar, elenen seçenekler, varsayımlar, plan, eşlikçi add_repo_ids depoları ve sonraki adımı kalıcı kontrol noktası olarak kaydeder.
- `complete_context` — Kayıtlı bir GDP süreklilik görevini lane ID, task ID ve mevcut bir kontrol noktası kimliğiyle tamamlandı olarak işaretler.
- `recall_context` — Tüm sohbet geçmişini yüklemeden belirli kontrol noktalarını veya segment geçmişini isteğe bağlı olarak geri çağırır.
- `inspect_workspace_coordination` — Seçili depodaki ekip koordinasyon başlıklarını, mesajlarını, dikkat kayıtlarını ve aktif dosya/sembol sahipliklerini okur.
- `manage_workspace_coordination` — Kimliği doğrulanmış bağlayıcı üzerinden çalışma alanı koordinasyon başlığı açar veya günceller (create_thread, post, reply, follow, acknowledge).
- `inspect_team_discussions` — Depoya ait yalıtılmış ekip sohbet başlıklarını, katılımcı profillerini ve yanıt davetlerini okur.
- `manage_team_discussions` — Yalıtılmış ekip sohbet alanında katılımcı profili ayarlar, yeni tartışma başlatır veya davetli yanıt kaydeder.
- `inspect_workspace_chronicle` — Koordinasyon olaylarını, aktif görevleri, dikkat maddelerini ve isteğe bağlı etkinlik nabzını zaman sıralı günlük olarak okur.
- `await_workspace_chronicle` — Sürekli yoklama yapmak yerine çalışma alanı Chronicle günlüğüne yeni bir olay düşmesini kısa süreli bekler.
- `prepare_planning_roles` — Seçili depo için GDP Desktop içinde en fazla üç adlandırılmış salt okunur planlama rol yuvası oluşturur veya yeniden kullanır.
- `assign_worker_scope` — Bir planlama rol yuvasına sorumluluk, izinli kaynaklar, kapsam dışı sınırlar, kanıt ölçütleri ve süre içeren salt okunur iş paketi atar.
- `external_agent` — Yerel kodlama ajanı oturumlarını politika altında keşfeder ve koordine eder. Codex, Antigravity, Claude Code, Gemini CLI ve ayrı izinlere bağlı Ollama adaptörleri vardır; OpenCode şemada tanınır, doğrulanmış yürütme desteği değildir. Codex ve Antigravity V2 işlem hazırlığı sözleşmelerine sahiptir.

### GİT YAYINI VE YAYIN AKIŞI (9) — `gdp-tools-publish`

- `probe_git_publication_admission` — Kimliği doğrulanmış çalışma alanı eşleşmesini, gelen yama sahipliğini ve çalışma hattı yayın hazırlığını salt okunur ön kontrolden geçirir.
- `request_git_publication` — Kesin seçili dosya yolları için yerel HEAD, dal, upstream ve dosya SHA kanıtlarıyla birlikte kalıcı bir Git yayın talebi oluşturur.
- `inspect_git_publication` — Belirli bir gpr_* Git yayın talebinin güncel durumunu ve kanıt özetini gizlilik korumalı olarak okur.
- `sync_upstream` — Yayın ön kontrolü uzak dalda ilerleme tespit ettiğinde yetkili yerel depoyu yapılandırılmış upstream dalına güvenli fast-forward eder.
- `inspect_newsroom` — Kalıcı çalışma alanı Chronicle kayıtlarından kanıt bağlantılı sürüm ve ürün haberi adaylarını sınıflandırır.
- `compose_newsroom_draft` — Newsroom içindeki tek bir adayı dahili Wire, sürüm notları, X veya LinkedIn için kanıta bağlı taslak metne dönüştürür.
- `inspect_wire` — Dahili çalışma alanı Wire akışında kayıtlı kanıt bağlantılı ürün gelişmelerini okur.
- `compose_wire_story` — Wire üzerindeki belirli bir kaydı seçilen biçime uygun, okunaklı özet taslağına dönüştürür.
- `record_wire_story` — Güncel bir Newsroom adayı için hazırlanan özet metni özel dahili Wire günlüğüne kaydeder.

### BULUT VE ALTYAPI KÖPRÜLERİ (6) — `gdp-tools-cloud`

- `inspect_cloud` — Çevrimiçi bir GDP düğümündeki yerel onaylı Google Cloud veya Cloudflare bağlantılarını, D1 şemalarını, sınırlı satır sorgularını ve VM/proje değişiklik önizlemelerini okur.
- `change_cloud` — Yerel onaylı bulut OAuth bağlantılarını başlatır/kapatır veya SHA-256 onaylı Google Cloud VM ve proje değişikliklerini iletir.
- `inspect_provider_inventory` — Belirtilen çevrimiçi GDP düğümündeki onaylı Google Cloud bağlantılarını ve en fazla 100 Compute Engine VM örneğinin durumunu okur.
- `manage_azure_vms` — İzin listeli Azure VM envanteri, R0-R5 risk planlaması, onay talebi, Managed Run Command çalıştırma ve uzlaştırma için birleşik Azure köprüsü.
- `inspect_google_cloud` — Çevrimiçi GDP düğümündeki doğrulanmış yerel gcloud hesaplarını ve GCP projelerini keşfeder; faturalandırma, etkin API’ler, IAM politikaları, hizmet hesapları, Cloud Run servisleri, Secret Manager üst verisi (yalnızca adlar), OAuth markaları ve Apps Script projelerini inceler; ya da Google Cloud ve sağlayıcılar arası sır rotasyonu değişikliklerini önizler.
- `manage_google_cloud` — Önceden önizlenmiş bir Google Cloud değişikliğini kesin onay SHA-256 özetiyle çevrimiçi GDP düğümünde uygular (proje kaydı, API açma/kapatma, ETag korumalı IAM bağları, Secret Manager kapsayıcıları, GCP + Cloudflare Pages + Apps Script arasında cihaz üstü CSPRNG sır rotasyonu veya Apps Script dosya güncellemesi) ya da izinli Console ekranını yerel tarayıcıda açar.

### HESAP VE GERİ BİLDİRİM (2) — `gdp-tools-identity`

- `get_profile` — Bağlı Me the Tech hesap profilini okur.
- `feedback` — Desktop çevrimdışıyken bile son geri bildirimleri listeler veya kullanıcının onayladığı hata, özellik, UX ya da genel geri bildirimi iletir.

### YEREL MODELLER VE UYGULAMALAR (5) — `gdp-tools-local-ai`

- `local_model` — Kurulu Ollama modellerini keşfeder, özetlerini inceler, tekli veya kalıcı toplu çıkarım yürütür; işleri gözler, sürdürür veya iptal eder.
- `inspect_local_app` — Kurulu Blender, Unity, Unreal Engine veya Godot profillerini, oturumları, sahne üst verisini ve görünüm görüntülerini keşfeder ve inceler.
- `manage_local_app_session` — GUI/headless oturum başlatır, yetkili yerel loopback oturumuna bağlanır veya yönetilen oturumu durdurur.
- `manage_local_app_assets` — Kaynak doğrulama seçenekleriyle çalışma alanı varlıklarını içe/dışa aktarır, sahne kaydeder, motor derlemelerini veya testlerini başlatır ya da izler.
- `run_local_app_script` — Desteklenen Blender, Unity, Unreal veya Godot oturumlarında sınırlı uygulamaya özgü betik yürütür; isteğe bağlı görünüm yakalar.

### BARINDIRILAN WEB VE TİCARET BAĞLANTILARI (6) — `gdp-tools-hosted-integrations`

- `inspect_wix` — Yetkili Wix siteleri, uygulamaları, ürünler, siparişler, CMS, sayfalar, SEO, randevular ve ilgili kaynakları inceler; tipli değişiklikleri önizler.
- `manage_wix` — Wix OAuth bağlantısını kurar/keser veya önizlenmiş içerik güncellemeleri, medya içe aktarımı ve site yaşam döngüsü değişiklikleri uygular.
- `inspect_google_web` — PageSpeed/CrUX, Search Console, GA4 ve Tag Manager okur; URL ve GTM sağlığını (duraklatılmış etiketleri eksik gerçek zamanlı uyarılardan ayıran tag_firing_breakdown ile) denetler; değişiklikleri önizler.
- `manage_google_web` — Artımlı Google yetenek paketlerini yetkilendirir veya önizlenmiş Search Console site haritası ve GTM taslak/yayın değişikliklerini uygular.
- `inspect_google_commerce` — Merchant API v1 ürünleri, retleri, raporları ve promosyonları; Business Profile konumları, değerlendirmeleri, performansı, yerel gönderileri ve soru-cevapları inceler.
- `manage_google_commerce` — Önizlenmiş Merchant ürün/promosyon güncellemeleri veya Business Profile değerlendirme yanıtı, gönderi ve çalışma saati değişikliklerini uygular.

### CLOUDFLARE PLATFORMU (6) — `gdp-tools-cloudflare`

- `inspect_cloudflare_d1_pages` — D1 şema, migration, salt okunur SQL grupları ve Time Travel yer imlerini; Pages proje, alan adı, dağıtım/günlük ve binding bilgilerini inceler; tek satır CAS, parametreli koşullu D1 SQL (veritabanı saati ve çoklu tablo EXISTS korumalı) veya Pages değişikliklerini yapılandırılabilir preview_ttl_seconds (varsayılan 24 saat) ile önizler.
- `manage_cloudflare_d1_pages` — Onaylı D1 veritabanı oluşturma, depo sınırlı migration, yer imi geri yükleme, tek satır CAS veya parametreli koşullu D1 SQL yazımları ve Pages proje/binding/dağıtım/alan adı işlemlerini uygular.
- `inspect_cloudflare_workers_storage` — Workers, route, KV namespace/key ve R2 bucket/object bilgilerini inceler; çalışma zamanını denetler, değişiklikleri önizler ve alındıları okur.
- `manage_cloudflare_workers_storage` — Önizlenmiş Worker sürüm yükleme/etkinleştirme, route güncelleme, KV namespace/key değişiklikleri ve R2 bucket oluşturma işlemlerini uygular.
- `inspect_cloudflare_edge` — Zone, DNS (RFC 9460 SVCB/HTTPS DNS-AID kayıtları dahil), önbellek, SSL, WAF, yönlendirme, Turnstile sitekey, analitik ve denetim kayıtlarını inceler; çoklu URL yapay zekâ ajan hazırlık denetimi (audit_agent_readiness) çalıştırır; yapılandırılabilir preview_ttl_seconds ile edge değişikliklerini önizler.
- `manage_cloudflare_edge` — İncelenmiş DNS (SVCB/HTTPS dahil), önbellek temizleme/ayar, zone, WAF, yönlendirme ve Turnstile değişikliklerini uygular.
