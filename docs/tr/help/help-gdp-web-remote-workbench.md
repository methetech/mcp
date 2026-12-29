# GDP Web’i platformlar arası uzak çalışma tezgâhı olarak kullanın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-web-uzak-calisma-tezgahini-kullanmak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/use-gdp-web-remote-workbench/](../../en/help/help-gdp-web-remote-workbench.md)  
> **MCP `doc_id`:** `help-gdp-web-remote-workbench` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

GDP Web’in (gdp.methe.tech) macOS ve Linux için birincil görsel çalışma tezgâhı, Windows içinse yerel güvenlik sınırlarına saygılı uzak kontrol ekranı olarak nasıl çalıştığını öğrenin.

---

## Cihazlarınızı bağlayın ve hedef çalışma alanını seçin

**GDP Web** (`https://gdp.methe.tech`), Me the Tech hesabınızla oturum açmış tüm çevrimiçi cihazlarınıza GDP Cloud üzerinden bağlanır. macOS ve Linux’ta tam görsel çalışma tezgâhınız olarak görev yapar; Windows’ta ise herhangi bir tarayıcıdan veya telefondan işleri takip edip müdahale edebilmeniz için GDP Desktop’ı yansıtır:

- **Cihaz seçici ve sağlık şeridi:** Üst cihaz seçiciden bağlı Windows, macOS ve Linux makineleriniz arasında anında geçiş yapın. Her cihaz kartı çevrimiçi durumunu, kurulu sürümünü, aktarım durumunu ve onaylı depo sayısını gösterir.
- **Hızlı depo değiştirici (`Ctrl+K`) ve düzen kısayolları:** Komut paletini açarak seçili cihazdaki onaylı depolar arasında hızla geçiş yapabilir, `Ctrl+1` / `Ctrl+2` ile İncele düzenini değiştirebilirsiniz.
- **Eşitlenmiş temalar ve dil:** GDP Web, Türkçe/İngilizce dil tercihinizi ve `Açık (Light)`, `Koyu (Dark)` veya `Renkli (Colored)` tema seçiminizi (`general.appearance`) otomatik uygular.

## Farkları, yamaları ve korumalı terminal çalıştırmalarını uzaktan inceleyin

**GDP Web → İncele (Inspect)** ekranından çevrimiçi yerel makineniz üzerinde tüm inceleme ve doğrulama döngüsünü yürütebilirsiniz:

- **Kaydedilmemiş Değişiklikler ve Fark Önizleme:** Değişen, izlenmeyen veya tüm depo dosyalarını sözdizimi renklendirmesiyle inceleyin; yerel politikanız izin veriyorsa seçici Git hazırlama, kaydetme (commit) ve gönderme (push) adımlarını gerçekleştirin.
- **Gelen Yama Kuyruğu ve Yama Doktoru:** ChatGPT, Claude, Gemini veya yerel ajanların gönderdiği yamaları okuyun, dosya değiştirmeyen **Yama Doktoru** ön kontrolünü çalıştırın, yamayı tamamıyla veya dosya bazında uygulayın, bayat taslakları reddedin ya da geri alma (rollback) başlatın.
- **Canlı Terminal ve Önerilen Kontroller:** Bekleyen doğrulama önerilerini görün, sınırlandırılmış korumalı kontrolleri başlatın, komut henüz çalışırken canlı çıktıyı izleyin, tam günlükleri açın ve kontrolden çıkan hatları uzaktan iptal edin.

> GDP Web’deki her fark incelemesi, yama uygulaması ve terminal çalıştırması yalnızca kendi yerel GDP Node’unuzda gerçekleşir; depo kaynak kodunuz bulutta kalıcı kopya olarak saklanmaz.

## Uzak güvenlik frenleri ile yalnızca yerel güvenlik kilitlerini ayırın

GDP Web bilinçli olarak tek yönlü güvenlik sınırıyla tasarlanmıştır: işi her yerden **durdurmayı** tek tıkla mümkün kılarken, hiçbir uzak tarayıcı oturumunun yerel makine güvenliğini sessizce gevşetmesine izin vermez:

- **GDP Web’den uzaktan yapabilecekleriniz:** **Acil Duraklatmayı (Emergency Pause)** anında devreye alma, çalışan terminal kontrollerini iptal etme, gelen yamaları reddetme, cihazı yeniden adlandırma veya bağlantısını kesme, `Cloud Sync v1` tercihlerini (tema, dil, geri alma sayısı) değiştirme, görüntülenen hesaba bağlı cihaz için **Cloudflare Güvenli Otopilot Modu**, süreli yetki penceresi, önizleme TTL süresi ve devre kesici eşiklerini yönetme ve denetim kayıtlarını inceleme.
- **Yalnızca yerel makinede sabitlenen işlemler:** Yerel güvenlik kuralları (`Local Security Policy · Pinned`) ve yerel yürütme politikaları (`Local Policy · Persistent`) — örneğin `gateway_approval_policy`, `privacy_context_mode`, `automation.isolation_profile`, **Hold My Beer** onayı, **Engellenen Komutlar** ve diskten yeni bir yerel klasör onaylama — doğrudan fiziksel makineden (GDP Desktop, macOS Menü Çubuğu, Linux Tepsisi veya yerel `gdp` CLI) onay gerektirir.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
