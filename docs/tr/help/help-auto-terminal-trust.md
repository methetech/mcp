# GDP’de otomasyon modunu seçin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/auto-terminal-guveni-ve-run-all-anlamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/understand-auto-terminal-trust-and-run-all/](../../en/help/help-auto-terminal-trust.md)  
> **MCP `doc_id`:** `help-auto-terminal-trust` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Manual, Assisted, Scoped Autopilot ve Hold My Beer; Windows, macOS, Linux ve GDP Web genelinde açık otomasyon kapsamları tanımlar. Auto-Run ve Auto-Apply ayrı depo izinleridir.

---

## Run, Run All ve Inspect simge düğmeleriyle başlayın

Hem Windows GDP Desktop’ta hem de Windows, macOS ve Linux düğümleri için **[GDP Web Ayarlar](https://gdp.methe.tech/settings)** ekranında **Settings → Automation & Execution** altındaki **Default Automation Execution Profile**; **Manual (Confirm Everything)**, **Assisted (Bounded Auto-Run)**, **Scoped Autopilot (Opt-in Repos)** ve **Hold My Beer (Fully Autonomous)** modlarını sunar.

**Inspect** ekranında (hem Desktop’ta hem GDP Web’de) **Auto-Apply**, **Auto-Run** ve **Run Everything** seçenekleri, üzerine gelindiğinde tam işlevini açıklayan ipuçlarına sahip kompakt simge düğmeleri olarak görünür. **Run** yazdığınız terminal komutunu, **Run All** ise komut alanını değil seçili depodaki bekleyen önerilen kontrolleri çalıştırır.

## Komut kurallarını belirleyin ve depoya izin verin

Inspect veya GDP Web’de hedef depoyu seçin. Gözetimsiz yürütülmesini istediğiniz işler için **Auto-Apply** veya **Auto-Run** izinlerini yalnızca o depoda gerektiği kadar açın ve **Settings → Automation & Execution** bölümünden depo bazlı izni doğrulayın.

**Her Zaman Çalıştır (Always Run)**, mevcut komutu veya seçili kontrolü hemen çalıştırır; yalnızca başarılı yürütme ve politika doğrulamasından sonra çıkarılan komut başlangıcını **Küresel İzin Verilen Komutlar (Global Allowed Commands)** listesine ekler. Bu liste cihazdaki tüm depolara uygulanır ancak tek başına bir depoya Otomatik Çalıştırma (Auto-Run) izni vermez. **Engellenen Komutlar (Blocked Commands)** ise yerel ve koşulsuz olarak durduran (fail-closed) bir engel listesidir; eşleşen komutları elle çalıştırma dahil her depoda engeller ve her zaman izin listesinden önceliklidir.

## Run Everything ve Hold My Beer’in kapsamını anlayın

- **Run Everything**, açık Run Everything ve Auto-Run izinleri verilmiş depolarda etkinleşen bir ayardır. Sınırlandırılmış doğrulama komutlarını tek tek onay almadan çalıştırır ve Auto-Apply’den bağımsızdır. Bilgisayar başından ayrılmadan önce Auto-Apply ayarını ayrıca kontrol edin.
- **Hold My Beer (Fully Autonomous)**, açık onayınızdan sonra onaylı depolar genelinde varsayılan otomasyonu genişletir: uygun gelen yamalar otomatik uygulanır, sınırlandırılmış kontroller gözetimsiz çalışır, **Greenfield Package Bootstrap** sayesinde henüz lockfile bulunmayan yeni depolarda bile `npm`, `pnpm`, `yarn` veya `bun` paket kurulumlarına izin verilir ve politikaya tabi yerel işlemler (yetkili `local.app_bridge.v1` yerel uygulama araçları veya açıkça izin verilmiş depo bazlı WSL2 aracı yetkileri gibi) tekrarlı onay pencereleri olmadan yürütülebilir.
- Hold My Beer açıkken bir depoya tanımladığınız istisna yalnızca o depoyu etkiler; başka profile geçtiğinizde kayıtlı depo ayarlarınız geri gelir.

> Hold My Beer’i açmadan önce onaylı depo listenizi gözden geçirin. Otomatik yamalar dosyaları değiştirir ve doğrulama komutlarının da yerel yan etkileri olabilir.

## Otomasyonu duraklatın ve ne çalıştığını kontrol edin

Acil Duraklatma (Emergency Pause), **Blocked Commands**, `PathFence` depo yol sınırları ve işletim sistemi sandbox kısıtlamaları Hold My Beer açıkken bile asla devre dışı bırakılamaz.

1. Tüm depolarda gözetimsiz otomasyonu anında durdurmak için **Settings → Automation & Execution** bölümünde (Windows Desktop’ta veya uzaktan [GDP Web](https://gdp.methe.tech/settings) üzerinden) **Emergency Pause All** düğmesini kullanın. Devam etmek istediğinizde **Resume Automation** seçeneğini kullanın.
2. Herhangi bir işi kapatmadan önce çalışma ağacı diff’ini, yama kaydını ve her bir kontrolün çıktısını doğrulayın. Dosyaları değiştirmeden otomasyonun neyi kabul edeceğini görmek için **Dry-Run Preview** kullanın.

## Effective Execution Policy kartını okuyun

Hold My Beer belirli yürütme sınırlarını artırır—örneğin 64 yerine 320 komut argümanına, argüman başına 2.048 yerine 10.240 karaktere ve otomatik hassas dosya taramasını koruyarak ilk/HMB seçili Git yayınında 250 dosyaya kadar izin verebilir. İstemci şemaları veya barındırılan veri limitleri daha dar olabileceğinden her zaman `inspect_limits` aracını ve etkin çalışma alanı politikasını kontrol edin.

**İzolasyon profili**, otomasyon profilinden ayrıdır. Hold My Beer altında doğrudan shell veya satır içi kod değerlendirmesi yalnızca doğrulanmış işletim sistemi çekirdeği izolasyonu (**Windows PSEC**, **macOS Seatbelt** veya **Linux bubblewrap**) etkin olduğunda ve yerel politika izin verdiğinde kabul edilir. Çekirdek izolasyonu yoksa GDP sessizce sınırsız shell yürütmesine geçmez. Sandbox dış ağ erişimi varsayılan olarak kapalıdır ve açık izin gerektirir (Fortress modunda kapalı kalır); aracılı Git işlemleri ve yetkili yerel köprüler kendi ayrı ağ ve onay politikalarını izler.

1. Desktop veya GDP Web’de **Settings → Automation** bölümünü açın ve komut listelerinin altındaki **Effective Execution Policy** kartından etkin izinleri ve sabit platform korumalarını okuyun.
2. Inspect’te seçili depo için **Per-Repository Consent** alanını kontrol edin; çünkü Manual, Assisted, Scoped Autopilot ve Hold My Beer aynı komut için farklı kararlar üretebilir.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- GDP Desktop Ayarlar → **Otomasyon** sayfasında Manuel, Destekli, Kapsamlı Otopilot veya Hold My Beer profilleriyle İzinli/Engelli komut listelerini yerelde ayarlayın; GDP Web güvenlik frenlerini görmek için sağa kaydırın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Otomasyon profillerini ve Hold My Beer durumunu macOS Menü Çubuğundan veya GDP Web **Ayarlar**’dan yönetin; Engelli Komutlar ve Seatbelt izolasyonu Mac’inizde her zaman yerelde korunur.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Otomasyon profillerini ve güvenlik frenlerini Sistem Tepsisi / `gdp` CLI veya GDP Web **Ayarlar** üzerinden yönetin; yerel Engelli Komutlar ve `bubblewrap` izolasyonu uzaktan gevşetilemez.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
