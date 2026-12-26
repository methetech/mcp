# ChatGPT’yi GDP’ye bağlayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/chatgptyi-gdpye-baglama/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/connect-chatgpt-to-gdp/](../../en/help/help-connect-chatgpt.md)  
> **MCP `doc_id`:** `help-connect-chatgpt` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Yerel GDP çalışması hesap gerektirmez. Uzak ChatGPT erişimi, oturum açmış Windows, macOS veya Linux GDP düğümünüze ulaşmak için resmî Git Diff Patcher eklentisini veya OAuth 2.1 destekli özel MCP sunucusunu kullanır.

---

## Yerel kullanımı veya hesaba bağlı erişimi seçin

GDP yerelde oturum açmadan çalışır; ancak uzak ChatGPT erişimi için yerel GDP düğümünüzün (Windows GDP Desktop, macOS Menü Çubuğu uygulaması veya Linux GDP Node) ChatGPT OAuth sırasında yetkilendirdiğiniz **aynı Me the Tech hesabıyla** oturum açmış olması gerekir. Önce hedef depoyu onaylayın—Windows’ta **Inspect** içinde, macOS ve Linux’ta ise Menü Çubuğu, Sistem Tepsisi, `gdp repo approve` veya **[GDP Web](https://gdp.methe.tech)** üzerinden.

Cihaz durumunu Windows’ta **Home → Health & Diagnostics** ve **Home → Account** kartlarından, macOS ve Linux’ta ise Menü Çubuğu veya Sistem Tepsisinden kontrol edin. Yerel GDP uygulamanızda henüz oturum açmadan tarayıcıda ChatGPT’yi yetkilendirirseniz, yerel düğümünüzün ChatGPT’de otomatik görünmesi için GDP içinde aynı Me the Tech hesabıyla oturum açın (veya sunulduğunda `gdp://` tarayıcı devrini onaylayın). İş akışları ve sağlayıcılar arası devirler için [ChatGPT ile GDP sayfasına](https://mcp.methe.tech/gdp/ile/openai/chatgpt) bakın.

## GDP MCP sunucusunu ekleyip yetkilendirin

**En hızlı yol — Resmî ChatGPT Eklentisi:** ChatGPT’deki onaylı [Git Diff Patcher eklentisini](https://chatgpt.com/apps/git-diff-patcher-bridge/asdk_app_6a11f8d088cc8191b6b6abf3eea51778) açın, **Connect** seçeneğini kullanın ve Me the Tech hesabınızla tarayıcı OAuth yetkilendirmesini tamamlayın. Bu akış için Developer Mode’u açmanız gerekmez.

**Özel MCP sunucu eklentisi (Business, Enterprise ve Edu):** Web üzerinde ChatGPT’de kenar çubuğundaki **Plugins** bölümünü açın, **+** düğmesini seçip **Add custom MCP server** seçeneğini kullanın. Ad olarak `Git Diff Patcher` ve uç nokta olarak `https://mcp.methe.tech/gdp/mcp` adresini girin. Sunucunun istediği kimlik doğrulama yöntemini yapılandırıp tarayıcı yetkilendirmesini tamamlayın, risk bildirimini inceleyip **Create as a plugin** seçeneğini kullanın. Konuşmada etkinleştirmeden önce keşfedilen araçları ve açıklamalarını inceleyin. Güncel arayüz için [OpenAI özel MCP sunucuları kılavuzuna](https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt) bakın.

Tam özel MCP desteği plana bağlıdır. Business, Enterprise ve Edu web üzerinde tam MCP özelliklerini destekler. Business çalışma alanında özel MCP sunucu eklentilerini yalnızca yöneticiler ve sahipler oluşturup yayımlayabilir; bu rolleri **Workspace settings → Members** bölümünden kontrol edin. Enterprise ve Edu yöneticileri ve sahipleri özel MCP bağlantıları oluşturup test edebilir. Yöneticiler RBAC ile seçili üyelere **Create plugins with MCPs** iznini verebilir; yayımlama yetkisi yalnızca yöneticiler ve sahiplerdedir. Pro hesapları özel MCP sunucularına bağlandığında tam yazma yetkili MCP erişimi yerine read/fetch izinleriyle sınırlı kalabilir.

Özel uygulama yayınlama akışında yönetici veya sahip Admin Console’da hedef çalışma alanını seçer, **Plugins → Manage Legacy Apps** bölümünde **Drafts**’ı açıp **Publish**’i seçer. Yayından sonra çalışma alanı üyeleri uygulamayı **Settings → Plugins** altında bulabilir. GDP burada görünmüyorsa bu çalışma alanına yayımlandığını ve üyenin erişim izni olduğunu kontrol edin. Kişisel bağlayıcı eklemek, uygulamayı çalışma alanına yayımlamakla aynı değildir.

## Hedefi ve yetkiyi doğrulayın

Depoyu barındıran Windows, macOS veya Linux bilgisayarında GDP’yi çalışır durumda tutun. Konuşmada **Git Diff Patcher** eklentisini etkinleştirin; araçları görünmüyorsa araç keşfini yenileyin, kullanılabilir cihazları ve çalışma alanlarını listeleyip tam GDP düğümünü ve depo çalışma alanını seçin. Sunuluyorsa salt okunur bir depo durumu isteğiyle başlayın.

Eklenti veya bağlayıcı yetkilendirmesi ve araçların görünmesi depoyu seçmez veya yerel politikayı aşmaz. Bir isteği tamamlanmış saymadan önce gelen yamaları, çalışma ağacı diff’ini ve kontrol çıktısını GDP Desktop **Inspect** veya **[GDP Web](https://gdp.methe.tech)** üzerinden inceleyin.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- ChatGPT’yi Me the Tech Hesap OAuth’u veya doğrudan `gdp://` Masaüstü aktarımıyla (Yerel Modda bile) `https://mcp.methe.tech/gdp/mcp` adresine bağlayın ve canlı çağrıları GDP Web **Geçit Etkinliği** ekranından doğrulayın (sağa kaydırın).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS Menü Çubuğu çalışma zamanınız Çevrimiçi iken ChatGPT’yi `https://mcp.methe.tech/gdp/mcp` adresine bağlayın; ardından her `list_repos`, `doctor_patch` ve `submit_patch` kanıtını GDP Web **Geçit Etkinliği** ekranında denetleyin.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux’ta `gdp-node` çevrimiçiyken (`gdp status`) ChatGPT’yi `https://mcp.methe.tech/gdp/mcp` adresine bağlayın; canlı araç yönlendirmesini ve yürütme kanıtlarını GDP Web **Geçit Etkinliği** sayfasında doğrulayın.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
