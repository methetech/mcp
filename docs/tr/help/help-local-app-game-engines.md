# Unity, Unreal Engine ve Godot ile çalışın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/unity-unreal-ve-godot-ile-calisma/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/work-with-unity-unreal-and-godot/](../../en/help/help-local-app-game-engines.md)  
> **MCP `doc_id`:** `help-local-app-game-engines` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Motor hazırlığını keşfedin, kesin projeyi inceleyin, doğrulanmış varlıkları içe aktarın ve GDP’nin türlendirilmiş yerel uygulama araçlarıyla build kanıtı toplayın.

---

## Kurulu motoru keşfedin ve projeyi bağlayın

`inspect_local_app` ve `operation: "discover"` ile `app: "unity"`, `"unreal"` veya `"godot"` ve onaylı proje deposunu seçin. Unity keşfi ProjectSettings/ProjectVersion.txt, Godot keşfi project.godot ile sürüm eşleştirebilir. GDP eksik motorları ya da SDK’ları kurmaz. `manage_local_app_session` launch veya attach öncesinde sürüm ve hazırlığı kontrol edin; yavaş başlatma ready yerine starting dönebilir. Farklı projeye bağlanmayın veya kullanıcının açtığı editörü sonlandırmayın.

## İnceleyin, üretin ve varlıkları içe aktarın

Kesin oturumda sahne durumu ve görüntü kanıtı için `inspect_scene`, `look` veya `snapshot` kullanın. `run_local_app_script` yalnızca yetkili, sınırlı motor betikleri içindir: Unity C#, Unreal Python veya Godot GDScript. Desteklenen işlemleri yalnızca genel şemaya değil motor hazırlığına göre seçin.

Blender’dan motora akışlarda eşleşen profille (unity_mobile_ar, unity_humanoid, unreal_fbx veya godot_glb) önizleyin veya dışa aktarın. `manage_local_app_assets.import_asset` ile depoya göreli varlık yolu ve beklenen kaynak SHA-256 değerini sağlayın; uygun Unity Assets/…, Unreal /Game/… veya Godot res://… hedefini seçin. Unity yapılandırılabilir rig içe aktarımı, isteğe bağlı prefab ve sahne bağlama sunar. Kaynak kanıtı eşleştiğinde `skip_if_unchanged` kullanın ve içe aktarılan varlığı editörde doğrulayın.

## Build alın ve gerçek çıktıyı doğrulayın

Kesin sahneyi onaylı yola kaydedin; varlık aracındaki `build` işlemini yalnızca desteklenen motor/hedef ve kurulu gerekli export şablonları veya SDK’lar ile kullanın. Unity asenkron build’de durum, günlük ve çıktı hash’i sorgulamak için build_id döndürebilir; EditMode ve PlayMode test seçimi de sunar. Build kimliği başarı kanıtı değildir. Gerçek çıktı yolunu, SHA-256 değerini, derleyici/test sonuçlarını ve ilgili görüntü durumunu inceleyin. Depo PathFence’i, yerel uygulama izinleri ve Emergency Pause geçerlidir.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Windows’ta `local.app_bridge.v1`, kurulu Unity, Unreal Engine ve Godot sürümlerini doğrudan keşfeder ve yönetilen editör süreçlerini Windows Job Object’lere (`KILL_ON_JOB_CLOSE`) bağlar.
- Motor izinlerini **Ayarlar → Otomasyon ve Yerel Yapay Zekâ** altından veya `gdp app-bridge grant <app_id> --repo <repo_id>` komutuyla yönetin.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS Apple Silicon üzerinde GDP, üçüncü taraf eklenti olmadan `/Applications` `.app` paketlerini tarar ve hazırlanan tüm varlıkları onaylı depo `PathFence` sınırında tutar.
- Uzak araç izinlerini ve yürütme günlüklerini **GDP Web** üzerinden izleyin.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux `x86_64` üzerinde GDP, Godot ve arka plan motor görevlerini sırları temizlenmiş alt ortamlar ve yalnızca `127.0.0.1` loopback RPC ile süreç grubu gözetiminde çalıştırır.
- İzinleri `gdp app-bridge list` ile inceleyin ve etkinliği **GDP Web**’den takip edin.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
