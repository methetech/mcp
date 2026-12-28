# macOS (Apple Silicon) üzerinde GDP kurulumu ve Menü Çubuğu

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/macos-apple-silicon-kurulum-ve-menu-cubugu/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/macos-apple-silicon-setup-and-menubar/](../../en/help/help-macos-install-and-menubar.md)  
> **MCP `doc_id`:** `help-macos-install-and-menubar` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

.dmg ve .tar.gz kurulumu, kullanıcı LaunchAgent yönetimi, yerel Menü Çubuğu uygulaması, AF_UNIX soket güvenliği ve GDP Web eşleştirmesini kapsayan eksiksiz macOS rehberi.

---

## GDP Node.app kurulumunu yapın ve kullanıcı LaunchAgent kaydını doğrulayın

GDP, yerel Apple Silicon (`arm64`) paketlerini `https://mcp.methe.tech/gdp/indir` adresinde hem `.dmg` disk görüntüsü hem de `.tar.gz` arşivi olarak sunar; `sudo` veya root yetkisi gerekmez:

1. `.tar.gz` arşivini açın (veya `.dmg` görüntüsünü bağlayın) ve açılan klasör içinden `./install.sh` betiğini çalıştırın.
2. Kurulum betiği varsa çalışan eski `GDPTray`, `GDPControl` ve `GDPNode` süreçlerini temiz biçimde durdurur, `GDP Node.app` paketini `~/Applications/GDP Node.app` konumuna kopyalar ve `~/.local/bin` içine CLI sembolik bağlantılarını (`gdp`, `gdp-node`, `gdp-control`, `GDPTray`) oluşturur.
3. Argümanlarında veya ortam değişkenlerinde hiçbir sır taşımayan, `0600` izinli kullanıcı düzeyi LaunchAgent dosyasını `~/Library/LaunchAgents/tech.methe.gdp-node.plist` konumuna (`RunAtLoad=true`, `KeepAlive=false`) yazar ve `gui/$(id -u)` oturumunuzda etkinleştirir.
4. `~/.local/bin` yolunun `PATH` içinde olduğundan (örneğin `~/.zshrc`) emin olun ve `gdp status` ile `gdp doctor` çalıştırarak sağlığı doğrulayın.

```bash
./install.sh
open "$HOME/Applications/GDP Node.app"
gdp status
```

## Yerel macOS Menü Çubuğu uygulamasını ve GDP Web’i kullanın

macOS’ta GDP, arka plan bellek yükünü en düşükte tutmak için yerel çalışma zamanı kontrolünü zengin görsel arayüzden ayırır:

- **Ultra hafif yerel Cocoa Menü Çubuğu (`GDPTray`):** Electron veya WebView yükü olmadan doğrudan Apple `Cocoa.framework` (`NSStatusBar`, `NSMenu`, `NSOpenPanel`, `NSPasteboard`) üzerine kuruludur. Menü Çubuğu simgesinden canlı Çekirdek/Gateway durumunu izleyebilir, tarayıcı geri dönüş akışıyla (`gdp://connect?challenge=...`) Me the Tech hesabınıza giriş yapabilir, yerel macOS klasör seçicisiyle depo onaylayıp kaldırabilir, otomasyon frenlerini yönetebilir ve tek tıkla **GDP Web** (`https://gdp.methe.tech`) ekranını açabilirsiniz.
- **GDP Web üzerinde tam görsel çalışma tezgâhı:** Safari, Chrome veya Arc’ta `https://gdp.methe.tech` adresini açarak sözdizimi renklendirmeli farkları inceleyebilir, gelen yamaları yönetebilir, Yama Doktoru çalıştırabilir, korumalı terminal kontrollerini izleyebilir ve cihazlarınızı yönetebilirsiniz; tüm yetki yerel `GDP Node.app` örneğinizde kalır.

> Depo onaylama veya kaldırma işlemini hem macOS Menü Çubuğu’ndan hem de terminalden (`gdp repo approve /mutlak/yol` ve `gdp repo remove <id|yol>`) yapabilirsiniz.

## macOS soket güvenliği, Seatbelt izolasyonu ve güncellemeleri doğrulayın

macOS yerel güvenliği, Windows’taki sıkı sınırları doğal Darwin mekanizmalarıyla uygular:

- **Kullanıcıya özel `AF_UNIX` IPC (sıfır TCP):** `gdp` CLI ve Menü Çubuğu uygulaması yalnızca `~/Library/Application Support/GDP/Node/core.sock` üzerinden 4 bayt uzunluk önekli UTF-8 JSON çerçeveleriyle (en fazla `1 MiB`) haberleşir. GDP bağlanmadan önce ne klasörün ne soketin sembolik bağlantı olmadığını, izinlerin `0600` olduğunu ve sahip kimliğinin `getuid()` ile eşleştiğini koşulsuz doğrular.
- **macOS Anahtar Zinciri ve Seatbelt (`sandbox-exec`):** Bağlı hesap kimlik bilgileri düz metin dosyalar yerine yerel yardımcı aracılığıyla macOS Anahtar Zinciri’nde (Keychain) saklanır; terminal izolasyonu ise `PATH` üzerinden taklit edilememesi için yalnızca `/usr/bin/sandbox-exec` sistem ikili dosyasını doğrular.
- **Güvenli yerinde güncellemeler:** En güncel macOS arşivini `https://mcp.methe.tech/gdp/indir` adresinden indirip `./install.sh` betiğini yeniden çalıştırın. Betik otomatik olarak `launchctl bootout` uygular, `~/Applications/GDP Node.app` paketini yeniler, LaunchAgent’ı günceller ve onaylı depolarınız ile ayarlarınızı korur. Günlükler `0700` izinli `~/Library/Logs/GDP/Node/` dizinindedir.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-26
