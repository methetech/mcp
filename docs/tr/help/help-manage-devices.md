# GDP cihazlarınızı yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktop-cihazlarini-yonetmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-gdp-desktop-devices/](../../en/help/help-manage-devices.md)  
> **MCP `doc_id`:** `help-manage-devices` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Eşleştirilmiş Windows, macOS ve Linux düğümlerini GDP Cloud ve GDP Web’den yönetin. Her cihaz işletim sistemini, kurulum kanalını ve sürümünü bildirir; canary dışa aktarımı yalnızca tanı meta verisi içerir.

---

## Hesap cihaz listenizi ve GDP Web’i açın

GDP kurulumlarınıza bağlı Me the Tech hesabıyla [GDP Cloud hesap çalışma alanını](https://methe.tech/profil/gdp-bulut) açın. **GDP cihazlarınız** bölümünde değişiklik yapmadan önce eşleştirilmiş her Windows, macOS ve Linux düğümünün görünen adını, işletim sistemini, dağıtım kanalını (`store`, `macos_app`, `linux_deb`, `linux_tar`), kurulu sürümünü, bağlantı durumunu ve son görülme zamanını kontrol edin.

Aktif düğümler arasında geçiş yapmak, depoları incelemek, otomasyon veya MCP araç ayarlarını değiştirmek ve uzaktan düğüm yeniden başlatma komutları vermek için canlı çalışma alanı **[GDP Web](https://gdp.methe.tech)** sayfasını kullanın. Son görülme zamanı son bildirilen heartbeat değeridir; belirli bir yamanın veya kontrolün o anda çalıştığını kanıtlamaz.

## Tek bir cihazı yeniden adlandırın veya erişimini kaldırın

Her Windows, macOS veya Linux makinenizi kolayca ayırt etmek için **GDP cihazlarınız** altında doğru cihazın yanındaki **Rename** işlemini kullanın. Yalnızca o makinenin hesaba bağlı erişimini kaldırmak istediğinizde **Revoke** seçin; site onay ister ve cihaz listesini hemen yeniler.

Hesap erişimini kaldırmak GDP’yi bilgisayardan kaldırmaz veya depo dosyalarını silmez; yerel Node sürecini durdurmakla da aynı şey değildir. Erişimi kaldırmadan önce bekleyen yamaları veya kontrolleri ve tam cihaz kimliğini doğrulayın.

## Cihaz bilgilerini dışa aktarın ve inceleyin

**GDP cihazlarınız** bölümündeki **Durum anlık görüntüsü dışa aktar (Canary snapshot)** işlemi `gdp-multidevice-canary-snapshot.json` dosyasını indirir. Gizlilik odaklı bu özet; düğüm sayısını ve yönlendirme kuralının etkinliğini (`routing_enforced`); düğüm kimliği (node ID), çevrimiçi durumu, istemci sürümü, kaynak parmak izi, yönlendirme dönemi ve çalışma zamanı sürüm değerlerini; ayrıca çalışma alanı kimliği, aktif durumu, Git dalı (branch), son commit (HEAD), değişmiş dosya durumu ve proje eşleşmesini içerir. Cihazın görünen adını, son görülme zamanını, depo dosyalarının içeriğini veya Etkinlik kayıtlarını içermez.

**Son cihaz etkinlikleri** hesap sayfasında ayrı gösterilir ve son cihaz güvenliği olaylarını kaydeder. Beklediğiniz bir makine listede görünmüyorsa listeyi yenileyin ve o cihazdaki GDP’nin çalışır durumda olup tam olarak aynı Me the Tech hesabında oturum açtığını doğrulayın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
