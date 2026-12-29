# Yapay zekâ istemcinizde hangi GDP MCP araçları kullanılabilir?

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktop-mcp-araclarini-secmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/choose-gdp-desktop-mcp-tools/](../../en/help/help-desktop-mcp-tool-exposure.md)  
> **MCP `doc_id`:** `help-desktop-mcp-tool-exposure` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

108 araçlık kaynak katalog anlık görüntüsü her yapay zekâ istemcisinde aynı değildir. Etkin görünürlük düğüm yeteneği, istemci politikası ve yerel izinlere bağlıdır.

---

## Desktop veya GDP Web’de bir araç hazır ayarı seçin

Windows GDP Desktop’ta **Settings → MCP Tools** bölümünü açın—veya **macOS**, **Linux** ve uzak Windows düğümlerinde tam ayar eşitliği için **[GDP Web Ayarlar](https://gdp.methe.tech/settings)** sayfasına gidin—ve **MCP Tool Catalog Exposure Preset** alanından **Recommended (Read + Inspect Queue)**, **Read-Only Safe**, **Full Developer Catalog** ya da **Custom Selection** seçin. Yalnızca hazır ayarın adından kesin araç listesini varsaymayın.

## Araçları inceleyin, filtreleyin ve özelleştirin

**Hosted MCP Tool Catalog Explorer** içinde araçları hızla daraltmak için **Settings** üst çubuğundaki kompakt arama kutusunu ve satır içi filtreleri kullanın. Tek tek araç anahtarlarını ve **Automatically enable newly added hosted MCP tools** (`tools.auto_enable_new`) ayarını inceleyin. Bir aracın görünürlüğünü değiştirmek depoyu onaylamaz, çalışma alanını seçmez veya yürütme politikasını aşmaz.

Bazı araçlar bağlı yerel düğümün **yeteneklerine bağlıdır (capability-gated)**: örneğin `local_model` (`local.inference.v1`), yerel uygulama ailesi (`inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`; `local.app_bridge.v1`) ve düğüm aracılı bulut yüzeyleri (`inspect_cloudflare_*` / `manage_cloudflare_*` ile `inspect_google_cloud` / `manage_google_cloud`; `provider.inspect.v1` ve `provider.change.v1`). Keşfedilebilirlik, yerel çalışma zamanının hazır olduğunu ya da yürütme izni bulunduğunu kanıtlamaz.

## 108 GDP aracı her yapay zekâ istemcisinde her zaman kullanılabilir mi?

Hayır. 30 Aralık 2026 kaynak katalog anlık görüntüsünde 108 araç yer alır; çağıran istemciye etkin görünürlük veya yürütme yetkisi garantisi değildir.

Sunuluyorsa oturumunuzdaki etkin canlı kataloğu okumak için `inspect_server` kullanın. Tam bir araç ve depo için `inspect_authority`, etkin şema ve veri sınırları için `inspect_limits` kullanın. Bunlar salt okunur kontrollerdir; yetki verilmesi veya yürütme kaydı değildir.

## Barındırılan katalog hazır ayarlarını karşılaştırın

Hazır ayarı değiştirdikten veya GDP Node’u güncelledikten sonra etkin araç listesini kontrol edin. Barındırılan katalog kurulu paket sürümünden bağımsız gelişebilir ve farklı yapay zekâ istemcileri araçları farklı biçimde filtreleyebilir. Sabit bir liste varsaymak yerine canlı etkin araç setini doğrulayın ve her yeni yeteneği açmadan önce elle incelemek istiyorsanız `tools.auto_enable_new` ayarını kapatın.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- GDP Desktop Ayarlar → **MCP Araçları** sayfasında Önerilen, Salt Okunur veya Tam ön ayarlarını seçebilir, araç arayabilir ve `tools.auto_enable_new` ayarını yönetebilirsiniz — GDP Web’deki karşılığı için sağa kaydırın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS’ta bulutla senkronize MCP araç ön ayarlarını ve cihaz bazlı ayarları GDP Web **Ayarlar** üzerinden yapılandırın (veya `gdp tools list` ile etkin araçları listeleyin).

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux’ta MCP katalog ön ayarlarını, bağlam sınırlarını ve cihaz bazlı araç ayarlarını GDP Web **Ayarlar** üzerinden yönetin veya `gdp tools list` ile yerelde doğrulayın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
