# Çalışma zamanı ve bağlantı ayarları referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ayarlar-calisma-zamani-ve-baglanti/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/settings-runtime-and-connection/](../../en/help/help-settings-runtime.md)  
> **MCP `doc_id`:** `help-settings-runtime` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-26

GDP Node’un arka plan sağlık kontrollerini nasıl zamanladığını, açık durdurmaları nasıl koruduğunu ve GDP Gateway bağlantısını nasıl canlı tuttuğunu yönetin.

---

## Güç profilini ve durdurma korumasını ayarlayın

**Ayarlar → Çalışma Zamanı (Settings → Runtime)** kategorisi, çalışma alanı güvenlik politikalarını değiştirmeden yerel GDP Node işçisinin yaşam döngüsünü ve enerji tüketimini yönetir:

- **`runtime.idle_profile`** — *Boşta Güç Profili (Idle Power Profile)* (`Cloud Sync v1`, varsayılan: `Balanced`). Seçenekler: `Balanced (2s - Recommended)`, `Economy (5s - Battery Saver)`. Dengeli mod hızlı durum güncellemeleri için 2 saniyede bir kontrol yapar; Ekonomi modu pilde çalışan dizüstü bilgisayarlarda arka plan uyanmalarını azaltmak için aralığı 5 saniyeye çıkarır.
- **`node.startup_behavior`** — *Node Başlatma ve Durdurma Koruması* (`Cloud Sync v1`, varsayılan: `Background worker`). Seçenekler: `Background worker (Default)`, `Keep paused after explicit stop`. GDP Node’u tepsiden, CLI’dan veya Ana Sayfa’dan özellikle durdurduğunuzda GDP kalıcı bir duraklatma kaydı tutar; siz yeniden başlatana kadar kimlik bilgileriniz korunur ve servis kendiliğinden açılmaz.

## Gateway aktarımını ve yeniden bağlanma sürelerini yapılandırın

Cihazınız uzak yapay zekâ istemcileri (ChatGPT, Claude, Gemini) veya GDP Web için GDP Cloud’a bağlıysa, bağlantı hızını ve oturum hatırlatıcılarını üç anahtar belirler:

- **`node.gateway_poll_seconds`** — *Gateway Yedek Yoklama Aralığı (saniye)* (`Cloud Sync v1`, varsayılan: `5`, geçerli aralık: `3`–`60`). Kısıtlı ağlarda uzun süreli bağlantı geçici olarak periyodik yoklamaya düştüğünde GDP Node’un GDP Gateway’i ne sıklıkla kontrol edeceğini belirler.
- **`node.gateway_keep_alive_enabled`** — *Kalıcı Gateway bağlantısını canlı tut* (`Cloud Sync v1`, varsayılan: `On`). Gelen yamaların, araç çağrılarının ve GDP Web komutlarının en düşük gecikmeyle ulaşması için kimliği doğrulanmış sıcak bir bağlantı kanalı tutar.
- **`node.reconnect_window_minutes`** — *Oturum Yeniden Bağlanma Hatırlatma Eşiği (dakika)* (`Cloud Sync v1`, varsayılan: `1440` [24 saat], geçerli aralık: `1`–`43200`). Etkileşimli bulut oturum politikasını yenilemeniz için uyarı gösterilmeden önce geçecek boşta kalma süresini ayarlar.

> `node.gateway_poll_seconds` değerini `5` saniyenin altına çekmek yalnızca yedek yoklama modunda sıklığı artırır; hızlı uzak komut teslimi için asıl etken `node.gateway_keep_alive_enabled` seçeneğinin açık kalmasıdır.

## Güvenli Yeniden Başlatma ile Windows yeniden başlatmasını ayırın

GDP Desktop, yerel işçileri toparlarken bilgisayarınızı asla yeniden başlatmaz ve işletim sistemi güncelleme süreçlerini atlatmaz:

- **`node.restart_distinction`** — *Uygulama Yeniden Başlatma ve Windows Yeniden Başlatma Farkı* (`Local Security Policy · Pinned`, varsayılan: `Safe Quiesce`). **Restart Safely** düğmesine tıklamak veya `gdp restart` çalıştırmak yalnızca yerel GDP Core ve GDP Node işçilerini düzenli biçimde durdurup yeniden başlatır; Windows’u yeniden başlatmaz ve Microsoft Store paket sahipliğine dokunmaz.
- **Önce `gdp doctor` kullanın:** **Ana Sayfa → Sağlık ve Tanılama** ekranında Çekirdek çevrimiçi fakat Aktarım çevrimdışı görünüyorsa, aktif kontrol kayıtlarını ve yama kuyruğu durumunu korumak için yeniden başlatmadan önce ağ bağlantısını ve `node.gateway_keep_alive_enabled` ayarını kontrol edin.

> **Yüzey:** `desktop` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-26
