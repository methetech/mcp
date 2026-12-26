# GDP Cloud, GDP Web ve yönetilen Gateway’i anlayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-cloud-ve-gatewayi-anlamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/understand-gdp-cloud-and-gateway/](../../en/help/help-cloud.md)  
> **MCP `doc_id`:** `help-cloud` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Yerel yürütme bilgisayarınızda kalır. Hesaba bağlı uzak erişim tarayıcı OAuth kullanır; Gateway istekleri ve sonuçları taşır, GDP Web ise Inspect, Terminal ve Ayarlar için tam tarayıcı çalışma alanı sunar.

---

## Bağlı çalışma için Gateway ve GDP Web’i kullanın

Hesaba bağlı barındırılan MCP için ortak GDP uç noktasını (`https://mcp.methe.tech/gdp/mcp`) uyumlu bir uzak istemciye ekleyin ve tarayıcıda Me the Tech hesabınızla OAuth yetkilendirmesini tamamlayın. Yetkilendirme sayfasında **Continue in GDP Desktop** sunuluyorsa `gdp://` devrini tamamlamak için kurulu uygulamayı (macOS ve Linux’ta Menü Çubuğu veya Sistem Tepsisi işleyicisini) açın. Windows’ta yerel Node, taşıma bağlantısı ve hesap eşleşmesini **Home → Health & Diagnostics** bölümünden; macOS ve Linux’ta ise Menü Çubuğu, Sistem Tepsisi veya `gdp doctor` üzerinden kontrol edin. GDP Free ile yerel çalışma için hesap veya yönetilen bağlantı gerekmez.

Oturum açmış kullanıcılar ayrıca Windows, macOS ve Linux cihazlarında diff incelemek, terminal kontrollerini onaylayıp çalıştırmak, depoları yönetmek, MCP araçlarını açıp kapatmak ve otomasyon politikalarını düzenlemek için **[GDP Web](https://gdp.methe.tech)** uzak çalışma alanını kullanabilir. [GDP Cloud hesap çalışma alanı](https://methe.tech/profil/gdp-bulut) planınızı, güncel kota dönemini, faturalandırmayı ve eşleştirilmiş cihazları gösterir. Gateway Token, yapay zekâ model token’ını veya yerel istek başına izni değil, yönetilen Gateway kaynak kullanımını ölçer.

## Sunucudaki durumu ve yerel sonucu ayrı okuyun

İstek paylaşılan hesap kapasitesini, cihazın kullanılabilirliğini, yerel onayı veya aynı depoda daha önce başlayan bir işi bekleyebilir. Tam iş veya işlem kimliğini ve bildirilen nedeni inceleyin. Gelen yamayı, güncel diff’i ve canlı terminal çıktısını GDP Desktop veya [GDP Web](https://gdp.methe.tech) içindeki **Inspect** ekranında kontrol edin. Kabul veya kuyruk durumu yerel yürütme kanıtı değildir. Yeni istek göndermeden önce belirsiz sonucu netleştirin.

## Hangi bağlamın aktarılabileceğini kontrol edin

Bağlı MCP ve GDP Web iş akışları sırasında seçili depo bağlamı, diff’ler ve kontrol sonuçları yönetilen hizmet üzerinden aktarılabilir. Yalnızca paylaşmak istediğiniz depoları onaylayın ve hassas bağlamı göndermeden önce inceleyin. Yerel depo dosyaları, korumalı yürütme ve politika denetiminde son yetki her zaman yerel GDP Desktop veya GDP Node çalışma zamanındadır.

> **Yüzey:** `cloud` · **Kategori:** `product-overview` · **Kaynak Doğrulama:** 2026-12-07
