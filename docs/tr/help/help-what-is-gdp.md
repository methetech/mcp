# Git Diff Patcher nedir?

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-nedir/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/what-is-gdp/](../../en/help/help-what-is-gdp.md)  
> **MCP `doc_id`:** `help-what-is-gdp` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Git Diff Patcher (GDP); Windows, macOS ve Linux üzerindeki Git depoları için yerel odaklı bir doğrulama ve kontrol düzlemidir. Depo, terminal ve politika yetkisi sizin bilgisayarınızda kalır.

---

## Windows, macOS veya Linux’ta yerelde başlayın

Git Diff Patcher (GDP); **Windows**’ta (native GDP Desktop çalışma alanı + yerel Node) ve **macOS Apple Silicon** ile **Linux x86_64**’te (GDP Node + native Menü Çubuğu / Sistem Tepsisi + CLI) yerel olarak çalışır; tam çapraz platform görsel inceleme, canlı terminal kontrolleri ve cihaz ayarları için **[GDP Web](https://gdp.methe.tech)** ile eşleşir. Onaylı bir Git deposunu—hatta henüz Git başlatılmamış normal bir proje klasörünü—açabilir, diff yapıştırabilir veya gelen yamayı inceleyebilir, güvenle uygulayıp odaklı kontroller çalıştırabilirsiniz. GDP Free ile Me the Tech hesabı olmadan yerelde çalışabilirsiniz.

## Gerektiğinde yapay zekâ istemcisi bağlayın

ChatGPT, Claude veya uyumlu başka bir uzak MCP istemcisinden çalışmak için [genel MCP bağlantı kılavuzunu](https://mcp.methe.tech/tr/gdp/mcp) izleyin ve tarayıcı OAuth ya da yerel Desktop devir akışını tamamlayın. Yönetilen Gateway istemciniz ile yetkili GDP düğümünüz arasında istek ve sonuç taşır; ancak her dosya yazma işlemi, korumalı kontrol, seçili Git yayını, yerel model çağrısı (`local_model`) veya eklentisiz yerel uygulama işlemi (`inspect_local_app` / `manage_local_app_*` / `run_local_app_script`, örneğin Blender veya Unity) bilgisayarınızdaki yerel politikaya tabidir.

## Öneriden doğrulamaya kadar değişikliği izleyin

Tam cihazı ve çalışma alanını seçin, önerilen diff’i Patch Doctor ön kontrolüyle inceleyin ve yalnızca hazır olduğunuzda uygulayın. Ardından GDP Desktop veya GDP Web’de çalışma ağacı diff’ini, tüm depo dosyalarını ve canlı kontrol çıktısını okuyun. Scoped Autopilot veya Hold My Beer otomasyonunu açarsanız hangi depoların ve işlemlerin kapsanacağını siz belirlersiniz ve Acil Duraklatma (Emergency Pause) ile her şeyi anında durdurabilirsiniz.

## Sonucu kendi bilgisayarınızda okuyun

Kuyruğa alınan öneri, diske yazılan yama, geçen korumalı kontrol ve uzak depoda doğrulanan Git push dört ayrı olaydır. Gerçekte ne olduğunu anlamak için yalnızca asistan özetine değil, her zaman yerel GDP kanıtlarına, çalışma ağacı diff’ine ve tam kontrol ya da yayın kayıtlarına bakın.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Windows hem yerel C++20 Win32 **GDP Desktop** çalışma tezgâhıyla hem de tarayıcıdan **GDP Web** (`gdp.methe.tech`) erişimiyle gelir — iki yüzeyi yan yana görmek için yukarıdaki görseli kaydırın.
- Hesapsız Yerel Modda veya hesap bağlantılı Bulut Modunda PSEC çekirdek izolasyonu ve isteğe bağlı WSL2 aracısıyla çalışır.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS (Apple Silicon), hafif yerel **Menü Çubuğu çalışma zamanı + `gdp` CLI** ikilisini tam görsel İncele, Terminal ve Ayarlar tezgâhınız olan **GDP Web** ile birleştirir.
- Yapay zekâ istemcileri `https://mcp.methe.tech/gdp/mcp` üzerinden bağlanırken Mac’inizde Seatbelt izolasyonu ve yerel onay sınırları korunur.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux (`x86_64`), yerel **Sistem Tepsisi / `systemd --user` çalışma zamanı + `gdp` CLI** ikilisini görsel fark inceleme, canlı terminal ve uzaktan denetim için **GDP Web** ile birleştirir.
- Uzak yapay zekâ istemcilerine sınırsız kabuk erişimi vermeden yerelde `bubblewrap` süreç izolasyonunu zorunlu kılar.

> **Yüzey:** `cross-surface` · **Kategori:** `concept` · **Kaynak Doğrulama:** 2026-12-28
