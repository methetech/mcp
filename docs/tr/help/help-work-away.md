# Bilgisayar başında değilken GDP otomasyonunu kullanın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/bilgisayar-basinda-degilken-ilerlemeye-devam-etme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/keep-work-moving-while-you-are-away/](../../en/help/help-work-away.md)  
> **MCP `doc_id`:** `help-work-away` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Başından ayrılmadan önce etkin otomasyon politikanızı, onaylı depoları ve Acil Duraklatma’yı kontrol edin; canlı çalışmayı herhangi bir cihazdan GDP Web üzerinden denetleyin veya duraklatın.

---

## Ayrılmadan önce kapsamı seçin

Windows GDP Desktop **Inspect** ekranında veya **[GDP Web](https://gdp.methe.tech)** üzerinde hedef depoyu seçip **Auto-Apply**, **Auto-Run** ve **Run Everything** simge düğmelerini kontrol edin (her simgenin üzerine gelerek tam açıklama ipucunu okuyabilirsiniz). **Scoped Autopilot** otomasyonu yalnızca açık izin verilen depolarla sınırlar; **Hold My Beer** açık onayınız sonrasında onaylı depolar genelinde varsayılan otomasyonu genişletir. Bilgisayar başından ayrılmadan önce seçili deponun gerçek etkin yürütme politikasını mutlaka inceleyin.

## Kuralları ve uzaktan denetim ya da duraklatmayı kontrol edin

Hem Windows GDP Desktop’ta hem de Windows, macOS ve Linux düğümleri için **[GDP Web Ayarlar](https://gdp.methe.tech/settings)** ekranında **Settings → Automation** altında **Allowed Commands**, **Blocked Commands**, depo onaylarını ve **Effective Execution Policy** kartını inceleyin. Depo yol sınırları (PathFence), engellenen komutlar, sandbox izolasyonu ve ağ sınırları Hold My Beer açıkken bile her zaman geçerlidir. Gözetimsiz otomasyonu anında durdurmak için yerelden veya GDP Web’den **Emergency Pause All** düğmesini kullanabilirsiniz.

Çalışan yerel düğüm ve uygun kuyruk kaydı ayrı koşullardır. Ayrılmadan önce Windows’ta **Home → Health & Diagnostics** bölümünden, macOS ve Linux’ta ise Menü Çubuğu veya Sistem Tepsisinden Node ve taşıma sağlığını doğrulayın. Bilgisayarınız çevrimiçi kaldığı sürece GDP Web üzerinden canlı kontrol çıktılarını izleyebilir, bekleyen terminal komutlarını onaylayabilir, diff’leri inceleyebilir veya başka bir bilgisayardan ya da telefondan otomasyonu duraklatabilirsiniz.

## Döndüğünüzde sonuçları okuyun

Hedef depoyu **Inspect** veya **GDP Web** içinde açın. Gelen kayıtları, çalışma ağacı diff’ini ve her bir kontrolün çıkış kodunu ile çıktısını ayrı ayrı karşılaştırın. Belirsiz bir işlemi yeniden denemeden önce tam işlem kaydıyla netleştirin; Git yayını ve harici dağıtımları ayrıca doğrulayın. Gözetimsiz otomasyon hiçbir zaman onaylı depo kapsamınız ve yerel güvenlik sınırlarınız dışındaki rastgele işlemleri yetkilendirmez.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Bilgisayar başından ayrılmadan önce GDP Desktop’ta sınırlı otomasyon zarfınızı ayarlayın; ardından masaüstü veya telefondan GDP Web üzerinden süreci izleyip tek tıkla **Acil Duraklatma** uygulayın (sağa kaydırın).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Uzaklaşırken macOS Menü Çubuğu çalışma zamanını açık bırakın ve canlı politika durumunu izlemek veya anında güvenlik freni (Duraklat / otomasyon düşür) uygulamak için GDP Web **Ayarlar**’ı kullanın.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux’ta `systemd --user` servisi `gdp-node`’u kararlı biçimde ayakta tutarken, GDP Web **Ayarlar** tüm onaylı depolar üzerinde uzaktan görünürlük ve tek tıkla Acil Duraklatma sağlar.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
