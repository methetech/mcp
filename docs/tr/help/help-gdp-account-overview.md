# GDP’de Me the Tech hesabınızı kullanın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-hesabinizi-anlamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/understand-your-gdp-account/](../../en/help/help-gdp-account-overview.md)  
> **MCP `doc_id`:** `help-gdp-account-overview` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

GDP Free ile hesap olmadan yerelde çalışabilirsiniz. Oturum açmak Windows, macOS veya Linux düğümünüzü uzak MCP istemcilerine, GDP Web’e ve hesaba özel plan limitlerine bağlar.

---

## Bağlantı şeklini seçin

GDP Desktop yerel depo çalışmasını oturum açmadan veya hesap bağlamadan destekler; **Home** ekranında **Continue without Account** seçeneğini kullanıp deponuzu **Inspect** içinde açmanız yeterlidir.

ChatGPT, Claude, diğer MCP istemcileri ve **[GDP Web](https://gdp.methe.tech)** üzerinden hesaba bağlı uzak erişim için Me the Tech hesabınızla oturum açın. Windows’ta **Home → Account** kartını kullanın: tarayıcı OAuth oturumunu başlatmak için **Sign In** düğmesine tıklayın, kartın altındaki **GDP Web** veya **Manage** düğmeleriyle web yüzeylerini açın ve cihaz bağlantısını kesmek istediğinizde Account kartının sağ üstündeki **Sign Out** düğmesini kullanın. macOS ve Linux’ta native Menü Çubuğu / Sistem Tepsisi menüsünden oturum açıp kapatabilir veya `gdp login` çalıştırabilirsiniz. Tarayıcı yetkilendirmesi **Continue in GDP Desktop** sunduğunda `gdp://` devrini tamamlayın ki yerel düğümünüz doğrudan hesabınıza bağlansın.

## Hesap, plan ve canlı cihazları web sitesinden izleyin

Aynı Me the Tech hesabıyla [GDP Cloud hesap çalışma alanında](https://methe.tech/profil/gdp-bulut) oturum açın. **GDP Cloud aboneliği** bölümünde **Abonelik detayları** (plan, durum, ödeme sağlayıcısı ve kota dönemi tarihleri), **Kaynak kullanımı** (aylık Gateway Token bütçesi, kullanılan ve kalan miktar) ve **Plan limitleri** yer alır. **GDP cihazlarınız** listesi eşleştirilmiş tüm Windows, macOS ve Linux düğümlerini ve bildirilen çevrimiçi durumlarını gösterir.

Tüm platformlarda günlük depo incelemesi, terminal kontrolleri ve uzak cihaz ayarları için **[GDP Web](https://gdp.methe.tech)** çalışma alanını açın. GDP cihazlarınız bölümünde bir cihazı yeniden adlandırmadan veya erişimini kaldırmadan önce bekleyen işleri inceleyin. Cihaza ulaşılamıyorsa GDP Desktop veya GDP Node’un çalıştığını ve hedef deponun onaylı olduğunu doğrulayın. Hesap erişimini kaldırma ve yerel çalıştırıcıyı durdurma farklı işlemlerdir; hiçbiri bekleyen işin tamamlandığını kanıtlamaz.

## Yerel sonucu Inspect’te okuyun

GDP Desktop içindeki **Inspect** ekranında veya [GDP Web](https://gdp.methe.tech) üzerinde hedef depoyu seçin. Gelen yamaya, çalışma ağacı diff’ine ve terminal çıktısına doğrudan bakın. Etkin abonelik veya çevrimiçi cihaz, depoda neyin değiştiğini kanıtlamaz.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Kenar çubuğundaki **Account • Ready (Hesap Hazır)** göstergesi ve Ana Sayfa **Hesap** kartı, GDP Desktop’ın Me the Tech hesabına mı bağlı olduğunu yoksa hesapsız Yerel Modda mı çalıştığını net gösterir.
- Bağlı cihaz filonuzu ve onaylı depolarınızı görmek için sağa kaydırıp GDP Web Genel Bakış’a geçin.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS Menü Çubuğundan (veya `gdp login` / `gdp logout`) oturum açıp kapatın; hesap genelindeki cihaz bağlarını ve plan durumunu **GDP Web Genel Bakış** ekranında izleyin.
- Yerel depo onay yetkisi her zaman Mac’inizde kalır; bulut profili bu yetkiyi genişletemez.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Sistem Tepsisi veya `gdp login` ile kimlik doğrulayın (`gdp status` aktif hesap bağını gösterir) ve bağlı düğümleri **GDP Web Genel Bakış** üzerinden izleyin.
- Yalnızca tek makinede yerel CLI akışı istediğinizde Linux’ta hesapsız Yerel Mod da kullanılabilir.

> **Yüzey:** `cloud` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-07
