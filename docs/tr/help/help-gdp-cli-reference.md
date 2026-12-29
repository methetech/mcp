# GDP CLI komut referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-cli-komut-referansi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/gdp-cli-command-reference/](../../en/help/help-gdp-cli-reference.md)  
> **MCP `doc_id`:** `help-gdp-cli-reference` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Windows, macOS ve Linux’ta desteklenen tüm gdp alt komutları, genel bayraklar (--json, --quiet, --no-color) ve sıfır TCP’li yerel IPC aktarım sınırları.

---

## Yerel IPC aktarımını ve genel bayrakları anlayın

`gdp` komut satırı aracı Windows (`gdp.exe`), macOS ve Linux genelinde harici bağımlılık olmadan ve yerel Çekirdek denetimi için hiçbir TCP portu açmadan çalışır:

- **Windows aktarımı:** İleti modunda geçerli kullanıcı SID’sine bağlı adlandırılmış boru (`\\.\pipe\MeTheTech.GDP.<SID>.v1`, en fazla `1 MiB` UTF-8 JSON).
- **macOS aktarımı:** `~/Library/Application Support/GDP/Node/core.sock` yolunda kullanıcıya özel `0600` izinli `AF_UNIX` soketi (4 bayt uzunluk önekli UTF-8 JSON, en fazla `1 MiB`).
- **Linux aktarımı:** `$XDG_RUNTIME_DIR/gdp/core.sock` (yedek yol `~/.local/state/gdp/core.sock`) üzerinde kullanıcıya özel `0600` izinli `AF_UNIX` soketi.
- **Genel çıktı bayrakları:** Betiklerde makine okunur çıktı için `--json`, tek satırlık özet için `--quiet`, ANSI renklendirmesini kapatmak için `--no-color` ekleyebilirsiniz.

> Windows’ta `gdp --version` kurulu GDP Node CLI yerine eski bir Python paketini gösteriyorsa, `PATH` sıranızda GDP Node yolunun önde olduğunu doğrulayın veya GDP Desktop içinden **GDP CLI** düğmesini kullanın.

## Çekirdek, depolar, cihazlar ve otomasyonu yönetin

Çekirdek sağlığı, hesap eşleştirme, onaylı depolar, cihazlar ve otomasyon politikalarının tümü terminalden yönetilebilir:

```bash
# Çekirdek yaşam döngüsü ve sağlık tanılaması
gdp status
gdp start | stop | restart
gdp version
gdp doctor
gdp core doctor

# Hesap eşleştirme ve cihaz eşitleme
gdp connect
gdp free
gdp device status
gdp device rename <yeni-ad>
gdp device sync

# Onaylı çalışma alanı yönetimi
gdp repo list
gdp repo status
gdp repo approve <mutlak-klasor>
gdp repo select <repo_id|yol>
gdp repo remove <repo_id|yol>

# Otomasyon profilleri, depo izinleri ve komut kuralları
gdp automation status | pause | resume | audit
gdp automation profile <manual|assisted|autopilot_scoped|hold_my_beer> --confirm
gdp automation grant <repo_id|yol> --auto-run --auto-apply --confirm
gdp automation revoke <repo_id|yol>
gdp automation allow list | add "<onek>" | remove "<onek>"
gdp automation block list | add "<onek>" | remove "<onek>"
```

## Yamalar, kontroller, ayarlar, köprüler ve tamamlamayı kullanın

İncele çalışma tezgâhındaki her işlem, ayar anahtarları, MCP araç kataloğu, WSL2 aracı izni, Yerel Uygulama Köprüsü izinleri ve kabuk tamamlama üreticisi `gdp` üzerinden kullanılabilir:

```bash
# Yamalar, geri alma anlık görüntüleri ve çalışma alanı dosyaları
gdp patch list
gdp patch inspect <patch_id>
gdp patch doctor <yama_dosyasi>
gdp patch apply <patch_id|--all> [--file <goreli>]
gdp patch unapply <patch_id> [--file <goreli>]
gdp patch reject <patch_id|--all>
gdp patch rollback [<anlik_goruntu_id>]
gdp patch rollback-list
gdp files list [--all] [--prefix <dizin>] [--repo <id|yol>]
gdp discard <yol...> [--repo <id|yol>] --confirm

# Doğrulama kontrolleri ve hatlar
gdp checks list [--repo <id|yol>]
gdp checks run <check_id> [--always-run] [--lane <1..24|main>]
gdp checks run --cmd "<komut>" [--cwd <goreli>] [--lane <n>]
gdp checks output <check_id> [--full]
gdp checks cancel [<check_id>|--all|--lane <n>]
gdp checks run-all

# Ayarlar, MCP araçları, yüzeyler, güncellemeler, bulut onayları ve köprüler
gdp settings | settings get <anahtar> | settings set <anahtar> <deger>
gdp tools list
gdp mcp | mcp tokens [--rotate local|gateway]
gdp cloud pending [--all]
gdp cloud review [--no-browser]
gdp cloud approve <request_id> --sha256 <hash>
gdp cloud approve --all-pending [--include-destructive]
gdp cloud reject <request_id>
gdp cloud token-connect [--no-browser]
gdp cloud autopilot status | set <strict|safe_prod_auto|full_cloud_hmb> | lease [--hours 24] | revoke
gdp cloud d1-list
gdp cloud d1-grant <connection_id> <database_id>
gdp open web | open docs | open settings | open <yol> [--line <n>]
gdp update --check | changelog
gdp wsl-broker list | status | grant | revoke
gdp app-bridge list | grant <app_id> [--repo <id>] [--no-code-exec] | revoke <app_id>
gdp completion powershell | bash | zsh
```

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Windows, kullanıcı SID’sine bağlı adlandırılmış boru (`\\.\pipe\MeTheTech.GDP.<SID>.v1`) üzerinden haberleşen yerel C++ `gdp.exe` ile gelir (`gdp cloud review`, `d1-list` ve `d1-grant` dahil).
- PowerShell betikleri için herhangi bir alt komuta `--json` veya `--quiet` ekleyin.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS, hiçbir TCP denetim portu açmadan `~/Library/Application Support/GDP/Node/core.sock` altında kullanıcıya özel `0600` `AF_UNIX` soketi kullanır.
- `gdp completion zsh` ile Zsh otomatik tamamlamasını üretin.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux, `gdp-node.service` kullanıcı servisinin arkasında `$XDG_RUNTIME_DIR/gdp/core.sock` (yedek `~/.local/state/gdp/core.sock`) soketini kullanır.
- `gdp completion bash` veya `gdp completion zsh` ile kabuk tamamlamasını etkinleştirin.

> **Yüzey:** `cross-surface` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-30
