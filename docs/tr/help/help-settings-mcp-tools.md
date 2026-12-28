# MCP araç kataloğu ayarları referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ayarlar-mcp-arac-katalogu/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/settings-mcp-tools-catalog/](../../en/help/help-settings-mcp-tools.md)  
> **MCP `doc_id`:** `help-settings-mcp-tools` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Erişim ön ayarları ve araç bazlı anahtarlarla ChatGPT, Claude, Gemini ve yerel IDE istemcilerine hangi barındırılan ve yerel GDP MCP yeteneklerinin açılacağını yönetin.

---

## Erişim ön ayarını ve otomatik açma politikasını seçin

**Ayarlar → MCP Araçları (Settings → MCP Tools)** paneli, elle JSON düzenlemeye gerek bırakmadan bağlı tüm yapay zekâ istemcilerinin görebileceği araçları yönetir:

- **`tools.exposure_preset`** — *MCP Araç Kataloğu Erişim Ön Ayarı* (`Cloud Sync v1`, varsayılan: `Recommended`). Seçenekler:
  - `Recommended (Read + Inspect Queue)`: Depo okuma, fark inceleme, yama kuyruğuna ekleme, doğrulama kontrolleri ve güvenli tanılamayı açarken yüksek etkili değişiklikleri sınırlandırır.
  - `Read-Only Safe`: Bağlı yapay zekâ istemcilerini yalnızca değişiklik yapmayan inceleme, arama, durum ve kanıt okuma araçlarıyla sınırlar.
  - `Full Developer Catalog`: Tipli yerel uygulama araçları (`inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`), `local_model`, `external_agent`, görsel dönüşüm ve seçici Git yayınlama dahil tüm barındırılan ve yerel yetenek yüzeyini açar.
  - `Custom Selection`: Aşağıdaki katalog listesinde herhangi bir aracı tekil olarak açıp kapattığınızda otomatik seçilir.
- **`tools.auto_enable_new`** — *Yeni eklenen barındırılan MCP araçlarını otomatik etkinleştir* (`Local Policy · Persistent`, varsayılan: `On`). Açık olduğunda yeni yayınlanan GDP Cloud MCP yetenekleri Masaüstü paket güncellemesi beklemeden kullanılabilir hale gelir; her yeni aracı açmadan önce elle incelemek istiyorsanız kapatın.

## Araç bazlı anahtarları ve değişmez güvenlik sınırlarını anlayın

İki ana kontrolün altında **Ayarlar → MCP Araçları**, canlı katalogdaki her yeteneği kategori etiketi (`core`, `repo`, `patch`, `checks`, `git`, `agents`, `apps`, `ai`) ve salt okunur işaretiyle listeler:

- **Temel yönelim araçları açık kalır:** `inspect_server`, `inspect_authority` ve `list_repos` gibi temel inceleme araçları, yapay zekâ istemcilerinin tahmin yürütmek yerine gerçek sınırları okuyabilmesi için etkin tutulur.
- **Bir aracı açmak yerel politikayı atlatmaz:** `request_git_publication`, `local_model`, `run_local_app_script` veya `submit_suggested_checks` araçlarını açmak şemayı görünür kılar; yürütme yine çalışma alanı onayını, yol çitini, Acil Duraklatmayı, Engellenen Komutları ve geçerli depo bazlı otomasyon izinlerini zorunlu kılar.
- **Barındırılan katalog genişlemesi:** Güncel yerel uygulama ailesi `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script` (`local.app_bridge.v1`); `local_app` ilan edilmeyen eski uyumluluk adıdır. Katalog değişikliği masaüstü güncellemesi gerektirmeyebilir; gerçek yürütme kurulu düğümün yeteneğine, uygulamaya ve yerel politikaya bağlıdır.

> Bir ön ayarı veya tekil araç anahtarını değiştirdikten sonra **Apply Changes** düğmesine bastığınızda filtre anında güncellenir; bazı yapay zekâ istemcileri araç listesini önbellekte tuttuğundan yeni bir sohbet başlatmanız veya bağlayıcıyı yenilemeniz gerekebilir.

## Etkin kataloğu CLI veya MCP üzerinden doğrulayın

Çok adımlı bir iş akışına başlamadan önce yapay zekâ istemcinizle yerel çalışma zamanının aynı etkin araç setinde buluştuğunu doğrulayın:

```powershell
gdp tools list
gdp tools list --json
```

Bir yapay zekâ sohbeti içinden de `search_tools` veya `inspect_authority` çağrısı isteyerek canlı yetenek listesini ve etkin otomasyon profilini (`manual`, `assisted`, `autopilot_scoped` veya `hold_my_beer`) doğrulayabilirsiniz.

> **Yüzey:** `desktop` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-28
