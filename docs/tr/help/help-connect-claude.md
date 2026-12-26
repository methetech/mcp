# Claude’u GDP’ye bağlayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/claudeu-gdpye-baglamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/connect-claude-to-gdp/](../../en/help/help-connect-claude.md)  
> **MCP `doc_id`:** `help-connect-claude` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Yerel GDP çalışması hesap gerektirmez. Claude uzak bağlayıcıları herkese açık GDP MCP uç noktasını kullanır ve oturum açmış Windows, macOS ya da Linux GDP düğümünüze doğrudan bağlanır.

---

## Yerel GDP düğümünüzü hazırlayın

Deponuzu barındıran **Windows**, **macOS** veya **Linux** bilgisayarında GDP’yi başlatın ve yerel Node servisinin çalıştığını doğrulayın. Hedef Git deposunu onaylayın—Windows’ta **Inspect** içinde, macOS ve Linux’ta ise native Menü Çubuğu / Sistem Tepsisi, `gdp repo approve <yol>` veya **[GDP Web](https://gdp.methe.tech)** üzerinden. Yerel depo çalışması hesap gerektirmez; uzak Claude erişimi ise oturum açmış Me the Tech hesabınızı kullanır.

Claude’un uzak MCP bağlayıcısı sunucuya yerel bilgisayarınızdan değil Anthropic hizmetinden erişir. Herkese açık HTTPS GDP uç noktası olan `https://mcp.methe.tech/gdp/mcp` adresini kullanın. Me the Tech hesabınızla tarayıcı OAuth yetkilendirmesini tamamlayın; yetkilendirme ekranı **Continue in GDP Desktop** sunduğunda (veya macOS/Linux’ta `gdp://` işleyicisini açtığında) yerel düğümünüzün temiz biçimde eşleşmesi için devri onaylayın.

## Claude bağlayıcısını ekleyip yetkilendirin

Uzak MCP özel bağlayıcıları Free, Pro, Max, Ultra, Team ve Enterprise planlarında Claude, Cowork ve Claude Desktop üzerinden kullanılabilir. Free hesapları bir özel bağlayıcıyla sınırlıdır.

Team veya Enterprise kuruluşuna bağlayıcı eklemek için **Organization settings → Connectors → Add → Custom → Web** yolunu izleyin. Team planında yalnızca Owners ve Primary Owners özel bağlayıcı ekleyebilir. Enterprise planında Owners, Primary Owners ve **Manage access to Libraries** iznini içeren özel role sahip kullanıcılar da ekleyebilir. Kuruluş bağlayıcısı eklendikten sonra her üye Claude’da **Customize → Connectors** bölümünü açıp **Git Diff Patcher** için **Connect** seçeneğini kullanır.

Bireysel Free, Pro, Max veya Ultra hesabında **Customize → Connectors** bölümünü açın, **+ Add** düğmesini ve ardından **Add custom connector** seçeneğini seçin. `Git Diff Patcher` adıyla `https://mcp.methe.tech/gdp/mcp` adresini girip Me the Tech tarayıcı OAuth akışını tamamlayın. Güncel plan ve kuruluş adımları için [Anthropic uzak MCP bağlayıcı kılavuzuna](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) bakın.

## Claude çalışma alanını doğrulayın

Konuşmada **+ menüsü → Connectors** yolunu kullanarak **Git Diff Patcher** bağlayıcısını etkinleştirin. GDP araçları görünmüyorsa araç keşfini yenileyin. Kullanılabilir cihazları ve çalışma alanlarını listeleyip tam GDP düğümünü ve depo çalışma alanını seçin. Sunuluyorsa salt okunur bir `git_status` isteğiyle başlayın.

Bağlayıcı yetkili olduğu halde deponuz görünmüyorsa GDP’nin çalıştığını, aynı Me the Tech hesabıyla oturum açtığını ve klasörün onaylı olduğunu kontrol edin. Gelen yamaları, çalışma ağacı diff’ini ve terminal sonuçlarını doğrudan GDP Desktop **Inspect** veya **[GDP Web](https://gdp.methe.tech)** ekranından doğrulayın; bağlayıcı yetkilendirmesi tek başına yerel bir değişikliğin çalıştığını kanıtlamaz.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Claude’u tek yetkili uç nokta olan `https://mcp.methe.tech/gdp/mcp` ile bağlayın (Masaüstü aktarımı veya hesap OAuth’u), Ayarlar → **MCP Araçları** bölümünü doğrulayın ve kanıtları GDP Web **Geçit Etkinliği** ekranında izleyin (sağa kaydırın).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS Menü Çubuğu çalışma zamanınız Çevrimiçi iken Claude’u `https://mcp.methe.tech/gdp/mcp` adresine bağlayın; birden fazla cihazınız varsa Mac düğümünüzü seçin ve kanıtları GDP Web **Geçit Etkinliği** ekranında doğrulayın.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux `gdp-node` servisiniz Çevrimiçi iken Claude’u `https://mcp.methe.tech/gdp/mcp` adresine bağlayın; hedef düğüm eşleşmesini ve kanıtları GDP Web **Geçit Etkinliği** sayfasında doğrulayın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
