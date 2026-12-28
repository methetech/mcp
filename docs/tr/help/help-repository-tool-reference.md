# GDP depo araçları referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-repository-arac-referansi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/gdp-repository-tool-reference/](../../en/help/help-repository-tool-reference.md)  
> **MCP `doc_id`:** `help-repository-tool-reference` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Kullanılabilir araçlar bağlantınıza, yerel GDP düğümünüzün yeteneklerine ve seçili çalışma alanına göre değişir. Her zaman o oturumda keşfedilen canlı araç listesini esas alın.

---

## Kullanılabilir araçları ve hedefi keşfedin

İstemcinizin araç listesini veya sunuluyorsa `search_tools` aracını kullanın. Hesaba bağlı Windows, macOS veya Linux düğümlerinde `list_gdp_nodes` ve `list_repos` ile cihazları ve depoları listeleyip iş istemeden önce tam hedefi bağlayın.

## İhtiyacınız olan en küçük okumayla başlayın

Önce odaklı salt okunur araçları kullanın: çalışma ağacı durumu için `git_status` (salt okunur `git symbolic-ref` dal denetimleri dahil), değişiklikler için `git_diff`, dosya ve dizin listesi için `list_files` / `read_folder` (`fs.list.v1` dosyaların yanında sınırlı `empty_directories` listesi de döndürür) ve kesin dosya içeriği için `read_file` / `read_files`. Sunuluyorsa gelen yamaları `list_incoming_patches`, kesin işlem sonuçlarını `inspect_operation` ile inceleyin. Kapsamı genişletmeden önce hedefi doğrulayın.

## Yama teslimini, doğrulamayı ve yerel yetenekleri ayrı tutun

`submit_patch` ve `submit_suggested_checks` yerel politika altında değişiklik veya doğrulama komutu kuyruklar; gerçek sonuçları GDP Desktop **Inspect** veya **[GDP Web](https://gdp.methe.tech)** içinde ayrı inceleyin.

Güncel `gdp-capability/1` düğümleri ilan edilip etkinleştirildiğinde isteğe bağlı yerel araçlar da sunabilir:
- **`local_model` (`local.inference.v1`):** uygulanmış adaptör yerel Ollama modellerini keşfeder ve politika denetimli tek turlu çıkarım sağlar (`metadata_only`, `local_artifact`, `remote_response`); diğer motorlar doğrulanmış adaptörler değildir.
- **Yerel uygulama araçları (`local.app_bridge.v1`):** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets` ve `run_local_app_script`; güvenli yürütülebilir keşfi, PathFence dosya hazırlığı, sınırlı headless/GUI yürütme ve yalnızca `127.0.0.1` loopback RPC üzerinden eklentisiz masaüstü/motor uygulamalarına (Blender, Unity, Unreal Engine, Godot) bağlanır. Önce inceleyin; oturum, varlık/kayıt/derleme ve betik işlemleri ayrı politika denetimli sözleşmelere sahiptir.
- **`feedback`:** kullanıcının açık isteğiyle gizli verileri maskelenmiş hata raporu veya özellik talebi göndermesini sağlar (kullanıcı talebi olmadan kendiliğinden çağrılmaz).

## Seçili çalışma alanının etkin politikasını kontrol edin

Bağlantınız sunuyorsa `inspect_authority` yetkiyi ve `capability_to_mcp_tools` eşlemesini, `inspect_limits` ise etkin sınırları bildirir. Varsa `live_policy_state` alanından etkin profili, politika sürümünü ve limit çarpanını okuyun. Çağrı yaparken her zaman istemcinizin keşfettiği MCP araç adlarını kullanın.

`gdp-capability/1` çalışma zamanı dahili yeteneklerini sürümlü bir manifestoyla bildirir—`fs.list.v1`, `fs.read.v1`, `fs.plan.v1`, `git.status.v1`, `git.publish.v1`, `local.inference.v1` ve `local.app_bridge.v1` buna örnektir. Bu kimlikler sabit MCP araç adları değil yetenek tanımlayıcılarıdır; gerçek yürütme her zaman seçili çalışma alanına ve etkin yerel politikaya bağlıdır.

## Toplu kontrol sonucunu veya yayın kaydını okuyun

`submit_suggested_checks` yanıtında `aggregate_outcome` varsa bunu her komutun kendi sonucuyla birlikte okuyun: `FULL_SUCCESS` tüm grubun, `PARTIAL_SUCCESS` yalnızca bir bölümünün geçtiğini; `POLICY_BLOCKED` ve `EXECUTION_FAILED` ise politika ile yürütme hatalarını belirtir. Kuyruktaki bir kontrol hâlâ onay veya tamamlanma bekliyor olabilir.

Hazır olma kontrolü için `probe_git_publication_admission`, açık `commit`, `commit_push` veya yetkili `bootstrap_remote` için `request_git_publication` ve kayıtlı kanıt için `inspect_git_publication` kullanın. `execute_plan` yalnızca desteklenen salt okunur adımlar içindir—yama veya Git yayını yazmalarını salt okunur planlara koymayın.

## Doğru cihaz ve çalışma alanı için yönlendirmeyi doğrulayın

`gdp-capability/1` kullanan barındırılan bir bağlantıda tam cihazı ve çalışma alanını seçmek için `select_gdp_node` kullanın. Araç `routing_enforced` ve Signed Execution Context desteği bildirirse Gateway, yönlendirilen işi o cihaz ve çalışma alanına kriptografik olarak bağlar.

Yerel bir istek göndermeden önce güncel seçimi `get_selected_gdp_node` ile doğrulayın; cihaz, depo veya istemci oturumu değiştiğinde tekrar kontrol edin. `compile_invocation_plan` araçları çağırmadan en fazla 12 önerilen çağrının statik ön denetimini yapar; `execute_plan` ise bağımsız olarak sunulan bir ila sekiz salt okunur işlemi sınırlı bir grupta yürütür. Toplu bir çıktıya güvenmeden önce `all_ok`, `requested_output_complete` ve kısmi kaynak işaretlerini inceleyin—statik doğrulama yerel onayın veya yürütme sonrası kanıtın yerini tutmaz.

> **Yüzey:** `cross-surface` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-28
