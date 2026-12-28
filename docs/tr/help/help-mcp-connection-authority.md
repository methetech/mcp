# GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/mcp-kimlik-ve-yetki-teshisi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/diagnose-mcp-identity-and-authority/](../../en/help/help-mcp-connection-authority.md)  
> **MCP `doc_id`:** `help-mcp-connection-authority` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

İşlem yapmadan önce bağlı hesabı, istemci kimliğini, etkin kataloğu, seçili düğümü ve yerel yürütme yetkisini ayırın.

---

## Hesabı ve kesin düğümü belirleyin

`get_profile` ile çağrıya bağlı Me the Tech hesabını belirleyin. `inspect_caller_identity`, ham kimlik bilgisi, hesap/oturum kimliği veya izin değil, gizlilikle sınırlı tanılama görünümü döndürür. Hesaba bağlı bağlantılarda `list_gdp_nodes` ile yetkili cihazları listeleyin, `select_gdp_node` ile hedefi seçin, ardından `get_selected_gdp_node` ve erişilebilir depo kimliklerini okuyun. Etkin cihazın veya çalışma alanının başka bir sohbetle aynı olduğunu varsaymayın.

## Etkin araç sözleşmesini keşfedin

`inspect_server` çağırana özel kataloğu ve rotayı açıklar; `search_tools` sunulan yetenekleri bulur; `inspect_tool` bir aracın kesin şemasını, açıklamalarını ve kullanılabilirliğini çalıştırmadan verir. `inspect_authority` ile katalog görünürlüğünü, derleyici/çalışma zamanı hazırlığını, çalışma alanı politikasını, onayı ve alt sağlayıcı erişimini ayırın. `inspect_limits` etkin sınırları bildirir. Katalog kaydı veya uyumlu şema her rota, plan veya cihazda yürütme garantisi değildir.

## Engelleri açıklayın ve giderin

`explain_policy_decision` kesin isteğin statik görünürlük, politika ve hedef önkoşullarını açıklar. Her argümanı doğrulamaz, onay almaz, aracı çalıştırmaz veya başarı garantilemez. Statik argüman doğrulaması için Flight Deck araçlarını kullanın. Hesap, düğüm, depo, yetenek veya onay hedeflenen kapsamdan farklıysa değişiklikten önce bağlamayı düzeltin. Tahminle farklı bir cihaz seçmek yerine kesin engeli kaydedin.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
