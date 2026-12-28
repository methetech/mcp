# GDP yerel uygulama araçlarıyla Blender ve masaüstü uygulamalarını yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/blender-ve-yerel-uygulamalari-otomasyonla-yonetmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/automate-blender-and-local-apps/](../../en/help/help-local-app-blender.md)  
> **MCP `doc_id`:** `help-local-app-blender` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

GDP’nin kalıcı yerel uygulama köprüsü sayesinde üçüncü taraf eklenti kurmadan Blender’ı canlı arayüz veya arka plan modunda nasıl güvenli biçimde yöneteceğinizi öğrenin.

---

## Yerel uygulama köprüsü nasıl çalışır

GDP, barındırılan uygulama profillerini tek bir kalıcı ve uygulamadan bağımsız yerel yürütme yeteneğinden (`local.app_bridge.v1`) ayırır. Üçüncü taraf MCP eklentileri, `uvx` sarmalayıcıları veya her yeni uygulama için masaüstü güncellemesi kurmak yerine GDP Node beş evrensel yapı taşı sunar:

- **Güvenli platformlar arası keşif (`discover`):** Güvenilmeyen yolları çalıştırmadan işletim sisteminin bilinen kurulum dizinlerinde, ek sürücülerde, kullanıcı klasörlerinde ve macOS `.app` paketlerinde kurulu uygulamaları tespit eder.
- **Yönetilen canlı oturumlar (`launch`, `status`, `list_sessions`, `stop`):** Uygulamaları dosya tabanlı `session.log` kaydıyla (Windows boru kilitlenmelerini önleyerek) başlatır, yavaş açılışları (`starting` → `ready`) izler ve alt süreçleri Windows Job Object (`KILL_ON_JOB_CLOSE`) ya da POSIX süreç gruplarına bağlar.
- **Çalışan uygulamaya bağlanma ve yerel RPC (`127.0.0.1`):** Canlı oturumlarla yalnızca `127.0.0.1` geri dönüş adresi üzerinden, yönlendirmesiz `http`, `tcp` veya WebSocket protokolleriyle haberleşir; kullanıcının açık bıraktığı bir uygulamadan ayrılırken süreci kapatmaz.
- **Tek seferlik arka plan çalıştırmaları:** Satır içi `{{...}}` parametre yer tutucuları, yol çitiyle doğrulanmış geçici çalışma alanı dosyaları ve çoklu PNG/JPEG/WebP görsel yakalamasıyla tek seferlik işleri tamamlar.
- **Barındırılan motor profilleri:** güncel şema Blender, Unity, Unreal Engine ve Godot profillerini listeler. Kurulum ve işleme uygunluğu `inspect_local_app` ile doğrulayın; profil desteği her sürüm veya cihazda tüm işlemleri garanti etmez. Eski `local_app` adı ilan edilmeyen uyumluluk takma adıdır.

## Eklentisiz Blender iş akışlarını çalıştırın

GDP’nin Blender profili, Blender 3.x, 4.x ve 5.x sürümlerini ek hiçbir eklenti kurmadan doğrudan Blender’ın yerleşik Python ve `bpy` motoruyla (`--python`) yönetir:

- **Okuma eylemleri:** `discover` (kurulu Blender yolunu ve sürümünü bulur), `status`, `list_sessions`, `inspect_scene` (nesneler, yüzey/köşe sayıları, malzemeler, koleksiyonlar, etkin kamera, çözünürlük ve işleme motoru hakkında yapısal özet döndürür) ve `look` (`256`–`1280` genişlik ve `256`–`1024` yükseklik arasında `solid`, `material`, `rendered` veya `wireframe` gölgelendirme ile `front`, `back`, `left`, `right`, `top`, `isometric` ve `three_quarter` kamera açılarından görüntü alır).
- **Değişiklik eylemleri:** `launch` (ana iş parçacığı güvenli `bpy.app.timers` kullanan etkileşimli `gui` modu veya `--background` arka plan modu), `import_asset`, `export_asset`, `save_scene`, `exec_code` (canlı veya arka plan oturumunda `48000` karaktere kadar `bpy` Python kodu çalıştırır) ve `stop`.

> Bir `.blend` sahnesini açmadan veya düzenlemeden önce `inspect_local_app` aracını `app: "blender"` ve `operation: "discover"` ile çağırın. Oturum yönetimi `manage_local_app_session`, varlık/kayıt/derleme işlemleri `manage_local_app_assets`, sınırlı betik çalıştırma `run_local_app_script` ile yapılır.

## Güvenlik sınırlarını ve CLI izinlerini yönetin

`local.app_bridge.v1`, **Hold My Beer** açık olduğunda bile aşılamayan sıkı güvenlik kuralları uygular:

- **Değiştirilemez engelli yürütülebilir listesi:** Genel kabuklar (`cmd`, `powershell`, `pwsh`, `bash`, `zsh`), betik yorumlayıcıları (`python`, `node`, `perl`, `ruby`), terminaller, indiriciler (`curl`, `wget`), kapsayıcı araçları (`docker`, `kubectl`) ve sistem yönetim araçları `local.app_bridge.v1` üzerinden asla başlatılamaz.
- **Temizlenmiş ortam değişkenleri:** Başlatılan her uygulama, GDP veya bulut belirteçlerinden tamamen arındırılmış bir ortam alır; yalnızca dar uygulama önekli (`BLENDER_*`, `GDP_APP_*` gibi) değişkenlere izin verilir.
- **Çalışma alanı yol çiti ve açık izinler:** Her `scene_file`, `asset_path` ve `export_path` onaylı deponuzun içinde doğrulanır. Hold My Beer açıkken onaylı depolar kesintisiz çalışır; aksi halde yerel izinleri CLI’dan yönetebilirsiniz:

```powershell
gdp app-bridge list
gdp app-bridge grant blender --repo <repo_id>
gdp app-bridge grant blender --repo <repo_id> --no-code-exec
gdp app-bridge revoke blender --repo <repo_id>
```

**Acil Duraklatma (Emergency Pause)** açıldığında tüm çalışma alanlarındaki `local.app_bridge.v1` yerel uygulama işlemleri anında durur.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
