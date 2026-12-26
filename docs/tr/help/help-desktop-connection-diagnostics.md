# GDP Desktop bağlantısını teşhis edin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktop-baglantisini-teshis-etmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/diagnose-gdp-desktop-connection/](../../en/help/help-desktop-connection-diagnostics.md)  
> **MCP `doc_id`:** `help-desktop-connection-diagnostics` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

MCP sunucusuna erişebilmek, yerel düğümün veya depo çalışma alanının hazır olduğunu tek başına kanıtlamaz.

---

## Sunucuyu, cihazı ve çalışma alanını ayrı kontrol edin

MCP bağlantısının başarılı olması, istemcinin sunucuya erişebildiğini gösterir. Hedef Desktop düğümünün yanıt verdiğini veya doğru deponun seçildiğini tek başına kanıtlamaz.

1. İstemci GDP’ye erişebiliyorsa inspect_server çağrısını yapın. Sunucu kimliğini, protokolü, bağlantı durumunu, etkin kataloğu ve gizli olmayan limitleri kontrol edin.
2. list_gdp_nodes çağrısını yapın. Hedef kurulumu görünen adı ve tam node_id değeriyle belirleyin. Hem durumunu hem de lastSeenAt değerini okuyun. Eski bir son görülme zamanıyla birlikte görünen online etiketi yeni bir heartbeat değildir.
3. Tam node_id ve workspace_id değerleriyle select_gdp_node çağrısını yapın. Ardından get_selected_gdp_node ile iki değeri de doğrulayın. Yalnızca düğüm seçmek depo çalışma alanını seçmez.

## Tam aracı ve hedefi kontrol edin

1. Tam araç adı ve repo_id için inspect_authority çağrısını yapın. Çalışma zamanı kurulumunu, etkin görünürlüğü, politikayı, hedefin hazır olmasını, onayı ve sonraki bileşenlerin kullanılabilirliğini birbirinden ayırır. Aracı çalıştırmaz veya izin vermez.
2. Etkin şemayı ve yürütme sınıfı limitlerini okumak için inspect_limits kullanın. Kapasite ayırmaz veya limiti aşmaz.
3. git_status gibi zararsız, salt okunur bir depo isteğiyle hedefi doğrulayın. Araç keşfini veya olumlu bir hazır olma kontrolünü yerel işlemin çalıştığının kanıtı saymayın.

Account Mode op_cap_* zaman aşımında tam operation_id değerini saklayın ve zaman aşımı kaydındaki node_id ile repo_id="@node" kullanarak inspect_operation üzerinden aynı işlemi uzlaştırın. incoming, suggestion, run veya task makbuzunda tam tipli işlem kimliğiyle ona ait repo_id değerini kullanın. İlk işlemin sonucu bilinmiyorken değişiklik isteğini yeniden göndermeyin.

## İstemci GDP’ye erişemiyorsa

Yapılandırılmış MCP uç noktasını, ağ erişimini ve istemcinin sunduğu yetkilendirme akışını kontrol edin. Uyumlu uzak istemciler için [genel MCP bağlantı kılavuzunu](https://mcp.methe.tech/tr/gdp/mcp) izleyin. Bağlı Me the Tech hesabını yalnızca hesaba bağlı erişimde doğrulayın. Bağlantıyı değiştirdikten sonra araç keşfini yenileyin.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Ana Sayfa → **Sağlık ve Tanılama** bölümü Çekirdek, İşçi/Düğüm, Geçit Aktarımı ve DPAPI kimlik doğrulamasını ayırır; tek tıkla **Güvenli Kurtarma**, **Raporu Kopyala** ve genişletilebilir **Detaylar** sunar.
- Bağlı makinelerinizin canlı bağlantı sinyali güncelliğini görmek için sağa kaydırıp GDP Web Cihazlar görünümüne geçin.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Menü Çubuğu bağlantı durumunu kontrol edin ve kesin aktarım/kimlik tanılaması için Terminal’de `gdp doctor` çalıştırın.
- Mac’inizin çevrimiçi kiralama durumunu, gecikmesini ve son sinyal zamanını GDP Web **Cihazlar** sayfasından doğrulayın.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Yerel servis ile geçit aktarımı arasındaki farkı ayırt etmek için `gdp doctor` komutunu `systemctl --user status gdp-node` ve `journalctl --user -u gdp-node -n 50` ile birlikte çalıştırın.
- Linux düğümünüzün canlı bağlantı rozetini GDP Web **Cihazlar** ekranında doğrulayın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
