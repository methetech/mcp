# Geliştirici, geri alma, ZIP ve MCP limitleri referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ayarlar-gelistirici-ve-limitler/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/settings-developer-and-limits/](../../en/help/help-settings-developer.md)  
> **MCP `doc_id`:** `help-settings-developer` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-26

Geri alma anlık görüntüsü saklama, ZIP arşivi koruma sınırları, yerel MCP köprü bağlaması (127.0.0.1:47831), bağlam bütçeleri ve doğrulama hattı tavanlarını yapılandırın.

---

## Geri alma saklama ve ZIP arşivi sınırlarını yapılandırın

**Ayarlar → Geliştirici (Settings → Developer)** ekranının üst bölümü, disk kullanımını dengeler ve çalışma alanı içe aktarımında sıkıştırma bombası (ZIP-bomb) saldırılarını engeller:

- **`rollback_keep`** — *Depo başına saklanacak geri alma anlık görüntüsü* (`Cloud Sync v1`, varsayılan: `10`, aralık `1`–`100`). Eski kayıtlar temizlenmeden önce depo başına kaç adet geri alma (rollback) anlık görüntüsünün saklanacağını belirler (diskte her zaman en az `1` kayıt korunur).
- **`archive_max_files`** — *ZIP içe aktarımında en fazla dosya sayısı* (`Local Security Policy · Pinned`, varsayılan: `10000`, aralık `1`–`100000`). Bu dosya sayısını aşan gelen ZIP arşivlerini reddeder.
- **`archive_max_uncompressed_mb`** — *ZIP içe aktarımında açılmış en fazla boyut (MB)* (`Local Security Policy · Pinned`, varsayılan: `512`, aralık `1`–`4096`). Çıkartılan arşivin toplam boyutuna kesin üst sınır koyar.
- **`archive_max_single_file_mb`** — *ZIP içe aktarımında tek dosya boyutu sınırı (MB)* (`Local Security Policy · Pinned`, varsayılan: `50`, aralık `1`–`512`). İçe aktarılan ZIP içindeki aşırı büyük tekil dosyaları engeller.
- **`archive_max_compression_ratio`** — *ZIP sıkıştırma oranı tavanı* (`Local Security Policy · Pinned`, varsayılan: `100`, aralık `5`–`1000`). Sıkıştırılmış boyutuna göre aşırı genişleyen girdileri diski korumak için reddeder.

## Yerel MCP köprüsünü ve bağlam okuma bütçelerini ayarlayın

Yerel IDE’ler veya komut satırı araçları makinenizdeki yerel MCP köprüsüne doğrudan bağlandığında GDP kesin yerel geri dönüş (loopback) izolasyonu, zorunlu taşıyıcı belirteç (bearer token) ve açık okuma bütçeleri uygular:

- **`mcp.enabled`** — *Yerel MCP köprü sunucusunu etkinleştir* (`Local Policy · Persistent`, varsayılan: `On`, **Çekirdek yeniden başlatması gerekir**). Yerel IDE’ler ve betikler için kimlik doğrulamalı yerel MCP uç noktasını açar.
- **`mcp.host`** — *Yerel MCP bağlama adresi (Loopback kilitli)* (`Local Security Policy · Pinned`, varsayılan: `127.0.0.1`, seçenekler: `127.0.0.1` veya `localhost`, **Çekirdek yeniden başlatması gerekir**). Köprünün yerel ağa veya internete açılmaması için yalnızca geri dönüş adresine kilitlidir.
- **`mcp.port`** — *Yerel MCP bağlama portu* (`Local Policy · Persistent`, varsayılan: `47831`, aralık `1024`–`65535`, **Çekirdek yeniden başlatması gerekir**). Yerel MCP köprüsü istekleri için kullanılan TCP portudur.
- **`mcp.require_token`** — *Yerel MCP istekleri için belirteç zorunluluğu* (`Local Security Policy · Pinned`, varsayılan: `Enforced (On)`). Kullanıcı oturumlarını yalıtmak için her zaman koşulsuz uygulanır.
- **`mcp.catalog_exposure_profile`** — *MCP Araç Kataloğu Profili* (`Cloud Sync v1`, varsayılan: `Compatibility`). Seçenekler: `Compatibility (Standard)`, `Efficiency Bootstrap`, `Read-Only Safe Subset`.
- **`mcp.max_read_file_kb`** — *Tek dosya okuma bütçesi (KB)* (`Cloud Sync v1`, varsayılan: `20480` [20 MB], aralık `64`–`102400`). `read_file` çağrılarının döndüreceği tek dosya boyutunu sınırlar.
- **`mcp.max_context_total_kb`** — *Toplam birleşik bağlam bütçesi (KB)* (`Cloud Sync v1`, varsayılan: `4096` [4 MB], aralık `128`–`32768`). Çoklu dosya paketi ve klasör okumalarındaki toplam veri tavanını belirler.
- **`mcp.max_search_results`** — *En fazla depo arama eşleşmesi* (`Cloud Sync v1`, varsayılan: `1000`, aralık `10`–`10000`). `search_repo` çağrısının döndüreceği toplam satır eşleşmesi sınırıdır.
- **`mcp.page_capture_extra_port`** — *Ek önizleme portu* (`Local Policy · Persistent`, varsayılan: `0`, aralık `0`–`65535`). Standart geliştirme portlarına ek olarak `capture_page_image` ekran görüntüleri için özel bir yerel loopback portunu onaylar (`0` ek portu kapatır).

> `mcp.enabled`, `mcp.host` veya `mcp.port` değiştiğinde yerel dinleyicinin güvenli biçimde yeniden bağlanması için Güvenli Yeniden Başlatma uyarısı gösterilir.

## Doğrulama planlarını ve yardımcı terminal hatlarını yönetin

Altı ayar, çok adımlı test planı sınırlarını ve İncele Terminal Kokpiti’nde kaç adet paralel yardımcı hat açılacağını belirler:

- **`verification_plan_max_commands`** — *Doğrulama planı başına en fazla komut* (`Local Policy · Persistent`, varsayılan: `20`, aralık `1`–`250`; Hold My Beer altında 5 kat artışla `100`).
- **`verification_plan_default_timeout_seconds`** — *Varsayılan doğrulama komut zaman aşımı (saniye)* (`Local Policy · Persistent`, varsayılan: `120`, aralık `5`–`3600`). Bir adım açık zaman aşımı bildirmediğinde uygulanır.
- **`verification_plan_max_timeout_seconds`** — *En fazla doğrulama zaman aşımı tavanı (saniye)* (`Local Policy · Persistent`, varsayılan: `3600`, aralık `30`–`7200`). İstenebilecek en yüksek komut zaman aşımı üst sınırıdır.
- **`auto_terminal_parallel_execution_enabled`** — *Paralel doğrulama hatlarını etkinleştir* (`Local Policy · Persistent`, varsayılan: `Off`). Çakışmayan doğrulama adımlarının küresel süreç sınırı içinde eşzamanlı çalışmasına izin verir.
- **`auto_terminal_global_process_limit`** — *Küresel eşzamanlı doğrulama süreç sınırı* (`Local Policy · Persistent`, varsayılan: `6`, aralık `1`–`64`; Hold My Beer altında 5 kat artışla `30`).
- **`developer.auxiliary_terminal_count`** — *Yardımcı Terminal Hatları (Birincil Hat Yanında)* (`Cloud Sync v1`, varsayılan: `2`, aralık `0`–`20`; Hold My Beer altında `10`). Birincil hat meşgulken İncele Terminal’de kaç paralel yardımcı terminal hattının hazır tutulacağını belirler.

> **Yüzey:** `desktop` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-26
