# Otomasyon, izolasyon ve yerel yapay zekâ ayarları referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ayarlar-otomasyon-ve-izolasyon/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/settings-automation-and-isolation/](../../en/help/help-settings-automation.md)  
> **MCP `doc_id`:** `help-settings-automation` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Ayarlar -> Otomasyon altındaki tüm yerel politika anahtarları: yürütme profilleri, Windows Çekirdek PSEC modları, eşzamanlılık ve zaman aşımı sınırları ile Ollama çıkarım izinleri.

---

## Yürütme profillerini ve Acil Duraklatmayı seçin

**Ayarlar → Otomasyon (Settings → Automation)** altındaki tüm ayarlar `Local Policy · Persistent` kapsamındadır; uzak web yüzeylerinin yürütme yetkisini sessizce yükseltememesi için yalnızca yerel cihazınızda saklanır:

- **`automation.default_profile`** — *Varsayılan Otomasyon Yürütme Profili* (varsayılan: `Scoped Autopilot`). Seçenekler: `Manual (Confirm Everything)`, `Assisted (Bounded Auto-Run)`, `Scoped Autopilot (Opt-in Repos)`, `Hold My Beer (Fully Autonomous)`. Hold My Beer, onaylı çalışma alanlarında tam otonom yürütmeyi (zorlamasız `git push`, seçici yayınlama ve 5 kat yürütme sınırı dahil) etkinleştirirken platform güvenlik korumalarını, yol çitini ve **Engellenen Komutlar** listenizi korumaya devam eder.
- **`automation.emergency_pause`** — *Acil Duraklatma (Küresel Otomasyon Durdurma Anahtarı)* (varsayılan: `Off`). Siz açıkça devam ettirene kadar tüm depolardaki gözetimsiz Tümünü Çalıştır, Otomatik Çalıştırma, Otomatik Uygulama, Yerel Yapay Zekâ ve Yerel Uygulama Köprüsü işlemlerini anında durdurur.

## İşletim sistemi çekirdek izolasyon kafesini ve ağ çıkışını yapılandırın

GDP, doğrulama komutlarını ve terminal kontrollerini yalnızca metin filtrelerine bırakmak yerine desteklenen her yerde işletim sistemi çekirdeği düzeyinde yalıtır:

- **`automation.isolation_profile`** — *Yürütme İzolasyon Kafesi (OS Kernel Sandbox)* (varsayılan: `Auto (Windows Kernel PSEC)`). Seçenekler:
  - `Auto (Windows Kernel PSEC)`: Mümkün olduğunda doğrulama iş yüklerini Windows 11 Çekirdek PSEC (AppContainer) içinde çalıştırır; kapsamlı sanal sürücü kökleri ve kısa AppContainer geçici dizini sayesinde üst dizin gezintisi açmadan yerel `workerd`, Miniflare, Wrangler ve `esbuild` SQLite testlerini çekirdek kafesi içinde destekler.
  - `Native Kernel PSEC (Fail-Closed)`: Windows Çekirdek PSEC kullanılamıyorsa yürütmeyi koşulsuz reddeder.
  - `Transactional (PSEC + Candidate)`: Dosya yazma işlemlerini aday bir çalışma alanında yalıtarak doğrulama sonrasında kontrollü biçimde terfi ettirir.
  - `Native Guarded (Job Object Only)`: Eski araç zincirleri ana sistem görünürlüğü gerektirdiğinde AppContainer yerine sınırlandırılmış Windows Job Object denetimi kullanır.
- **`automation.sandbox_allow_network`** — *Korumalı Alan Ağ Çıkışına İzin Ver (`network_required`)* (varsayılan: `Off`). Hold My Beer modunu onayladığınızda otomatik açılır ve yalnızca `network_required=true` bildiren komutlara dış ağ izni verir. Kapattığınızda korumalı alan komutları çevrimdışı kalır; Fortress modunda ağ çıkışı her zaman engellenir.

> İzolasyon Kafesi seçicisinin hemen altında **İzin Verilen Komutlar** ve **Engellenen Komutlar** listeleri yer alır; tam önek eşleşme kuralları için Komut Kuralları rehberine bakın.

## Gözetimsiz anahtarları ve kaynak sınırlarını belirleyin

Ayrıntılı onay kutuları ve sayısal üst sınırlar, kontrolden çıkan süreçlerin işlemci, bellek veya zaman tüketmesini engeller:

- **`automation.run_everything_enabled`** — *Tümünü Çalıştır (Run Everything)* (varsayılan: `Off`). Açıkça izin verilmiş depolarda tüm sınırlandırılmış doğrulama komutlarının otomatik çalışmasına izin verir; yıkıcı Git komutları, ham kabuklar ve depo dışı yollar engelli kalır.
- **`automation.auto_run_enabled`** — *Doğrulama Komutlarını Otomatik Çalıştır* (varsayılan: `Off`). Açık Otomatik Çalıştırma (Auto-Run) izni bulunan depolarda kabuksuz doğrulama kontrollerini otomatik yürütür.
- **`automation.auto_apply_enabled`** — *Kapsamlı Yamaları Otomatik Uygula* (varsayılan: `Off`). Açık izin verilmiş depolarda doğrulanmış birleşik fark yamalarını ön kontrol ve geri alma anlık görüntüsüyle otomatik uygular; izinsiz depolar için elle onay zorunlu kalır.
- **`automation.stop_on_error`** — *İlk Hatada Doğrulama Hattını Durdur* (varsayılan: `On`). Herhangi bir adım sıfırdan farklı çıkış kodu döndürdüğünde kalan komutları durdurur.
- **`automation.dry_run_preview`** — *Kuru Çalıştırma Önizleme Modu* (varsayılan: `Off`). Dosyaları değiştirmeden veya süreç başlatmadan komutları doğrular ve yamaları `git apply --check` ile test eder.
- **`automation.max_concurrency`** — *En Fazla Eşzamanlı Otomasyon Hattı* (varsayılan: `2`, aralık `1`–`40`; Hold My Beer altında 5 kat artışla `10`).
- **`automation.command_budget_per_run`** — *Çalıştırma Başına En Fazla Doğrulama Komutu* (varsayılan: `10`, aralık `1`–`250`; Hold My Beer altında 5 kat artışla `50`).
- **`automation.command_timeout_seconds`** — *Otomasyon Komut Zaman Aşımı (saniye)* (varsayılan: `120`, aralık `5`–`3600`; Hold My Beer altında 5 kat artışla `600`).
- **`automation.process_limit`** — *Otomasyon Alt Süreç Sınırı* (varsayılan: `4`, aralık `1`–`64`; Hold My Beer altında 5 kat artışla `20`).
- **`provider_broker.cloudflare_autopilot_mode`** — *Cloudflare Güvenli Otopilot Modu* (varsayılan: `Strict (Manual Review)`). Seçenekler: `Strict (Manual Review)`, `Safe Prod Auto (Reversible + Snapshots)` (geri alınabilir DNS, önbellek, zone, WAF, yönlendirme, Pages dağıtımı ve gizli olmayan ortam değişkeni işlemlerini değişiklik öncesi anlık görüntüyle yürütür) ve `Full Cloud HMB (Requires Lease + HMB)` (Hold My Beer ve etkin süreli yetki penceresi birlikte açıkken tüm geri alınabilir Cloudflare işlemlerini kapsar; gizli değişkenler, apex/MX/NS DNS ve yıkıcı silmeler her zaman elle onay gerektirir).
- **`provider_broker.cloudflare_autopilot_lease_until`** — *Cloudflare Otopilot Süreli Yetki Penceresi* (varsayılan: `Inactive (0h)`). Seçenekler: `Devre Dışı`, `1 Saat`, `8 Saat`, `24 Saat (Önerilen)` veya `7 Gün (168 Saat)`; süre dolduğunda otomatik olarak `Strict` moduna döner.
- **`provider_broker.preview_default_ttl_seconds`** — *Bulut Değişiklik Önizleme Geçerlilik Süresi (saniye)* (varsayılan: `86400` / 24 saat, aralık `300`–`604800`).
- **`provider_broker.autopilot_max_changes_per_10m`** — *Bulut Otopilot Devre Kesicisi (10 dakikada en fazla işlem)* (varsayılan: `30`, aralık `1`–`200`).

## Yerel Yapay Zekâ ve Çıkarım Aracısını yönetin

**Ayarlar → Otomasyon** ekranının alt bölümü, Ollama (`127.0.0.1:11434`) için yerel geri dönüş (loopback) adresine sabitlenmiş çıkarım aracısını (`local.inference.v1`) kontrol eder:

- **`local_inference.enabled`** — *Yerel Yapay Zekâ / Çıkarım Aracısını Etkinleştir* (varsayılan: `On`). Yerel model keşfi, doğrudan çıkarım, toplu işler ve Ollama ajan oturumları için ana anahtardır; kapatıldığında Hold My Beer açık olsa bile tüm yerel yapay zekâ çağrıları durur.
- **`local_inference.permission_mode`** — *Yerel Yapay Zekâ İzin Modu* (varsayılan: `Inherit GDP Policy`). Seçenekler: `Inherit GDP Policy (HMB)` (onaylı depolarda Hold My Beer politikasını izler), `Discovery Only` (yalnızca salt okunur model envanterine izin verir) ve `Explicit Scope Toggles` (yalnızca aşağıdaki bireysel onay kutularını uygular).
- **`local_inference.allow_discovery`** — *Yerel Model Keşfine İzin Ver (Ollama)* (varsayılan: `On`). `127.0.0.1:11434` üzerinde salt okunur model listesi, özet (digest) incelemesi ve sağlık kontrollerine izin verir.
- **`local_inference.allow_inference`** — *Doğrudan Yerel Çıkarıma İzin Ver* (varsayılan: `Off`). Hold My Beer kapalıyken veya Açık Kapsam Anahtarları etkinken kabuk/araç yürütmesi olmadan tek turlu yerel çıkarıma izin verir.
- **`local_inference.allow_batch`** — *Yerel Toplu Çıkarım İşlerine İzin Ver* (varsayılan: `Off`). Kontrol noktası ve kaldığı yerden devam etme özellikli bildirim tabanlı toplu çıkarım işlerine izin verir.
- **`local_inference.allow_agent_session`** — *Yerel LLM Ajan Oturumlarına İzin Ver (Ollama)* (varsayılan: `Off`). Yerel Ollama modelleriyle çalışan çok turlu Dış Ajan Çalışma Zamanı oturumlarını ayrıca sınırlar; tek turlu çıkarım izni ajan özerkliğini otomatik açmaz.
- **`local_inference.max_concurrency`** — *En Fazla Eşzamanlı GPU İşi* (varsayılan: `1`, aralık `1`–`4`). Ekran kartı belleğinin (VRAM) dolmasını önlemek için tekil çıkarım, toplu işler ve Ollama ajan oturumları arasında ortak eşzamanlılık sınırı uygular.
- **`local_inference.max_keep_alive_seconds`** — *En Fazla Bellekte Tutma Tavanı (saniye)* (varsayılan: `300`, aralık `0`–`3600`). Uzak çağrıların modelin bellekte kalması için isteyebileceği en uzun `keep_alive` süresini sınırlar.

> **Yüzey:** `desktop` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-30
