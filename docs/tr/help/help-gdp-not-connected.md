# Yapay zeka istemciniz GDP’nin bağlı olmadığını söylüyor

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/chatgpt-gdp-bagli-degil-diyor/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/chatgpt-says-gdp-is-not-connected/](../../en/help/help-gdp-not-connected.md)  
> **MCP `doc_id`:** `help-gdp-not-connected` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Araç listesinin görünmesi, sunucuya erişilmesi ve yerel deponun hazır olması birbirinden farklı durumlardır.

---

## Uç noktayı ve yetkilendirmeyi kontrol edin

Uyumlu uzak MCP istemcilerinde ortak uç noktanın https://mcp.methe.tech/gdp/mcp olduğunu doğrulayın ve istemcinin sunduğu yetkilendirme akışını tamamlayın. İstemci hiçbir GDP sunucu aracını çağıramıyorsa depoyu değiştirmeden önce uç noktayı, ağ erişimini ve yetkilendirmeyi kontrol edin.

inspect_server yanıt veriyorsa Gateway’e erişilebiliyor demektir. Sunucu kimliğini, protokolü, bağlantı durumunu ve etkin kataloğu okuyun. Yanıt vermiyorsa depo veya çalışma alanını değiştirmek bağlantı sorununu çözmez.

## Desktop cihazını ve çalışma alanını kontrol edin

list_gdp_nodes çağrısını yapıp hedef Desktop kurulumunu tam node_id değeriyle belirleyin. Durum ve lastSeenAt değerlerini birlikte okuyun; eski zaman damgasıyla bildirilen online durumu güncelliğini yitirmiş olabilir.

Tam düğüm ve çalışma alanını select_gdp_node ile seçin; ardından get_selected_gdp_node ile ikisini de doğrulayın. İstemci doğru depoyu hedeflemeden yama göndermeyin.

## Keşif ile yürütmeyi ayırın

GDP araçları görünmüyorsa istemcinin araç keşfini yenileyip etkin kataloğu inceleyin. Belirli bir araç görünmesine rağmen engelleniyorsa tam araç ve repo_id için inspect_authority kullanın. Güncel şema ve limitleri anlamak için inspect_limits çağrısını yapın.

Bir aracın keşfedilmesi veya olumlu yetki incelemesi yerel çağrının çalıştığını kanıtlamaz. Hedefi salt okunur bir depo isteğiyle doğrulayın. operation_id değeri op_cap_ ile başlayan Account Mode zaman aşımında inspect_operation aracını repo_id="@node" ve zaman aşımı makbuzundaki node_id ile kullanın. incoming, suggestion, run veya task makbuzunda tam tipli işlem kimliğini ve ona ait repo_id değerini kullanın. İlk işlemin sonucu bilinmiyorken değişiklik isteğini yeniden göndermeyin.

> **Yüzey:** `cross-surface` · **Kategori:** `troubleshooting` · **Kaynak Doğrulama:** 2026-12-07
