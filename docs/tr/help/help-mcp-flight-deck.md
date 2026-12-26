# MCP çağrısını çalıştırmadan önce kontrol edin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/flight-deck-ile-mcp-cagrilarini-preflight-etmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/preflight-mcp-calls-with-flight-deck/](../../en/help/help-mcp-flight-deck.md)  
> **MCP `doc_id`:** `help-mcp-flight-deck` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

compile_invocation_plan en fazla 12 çağrının statik ön denetimidir; execute_plan ayrı olarak bir ila sekiz uygun salt okunur aracı çalıştırır.

---

## Etkin yeteneği keşfedin

İstemcinin güncel araç listesini okuyun. Sunuluyorsa inspect_server etkin kataloğu bildirir; search_tools da görünür bir aracı bulmaya yardımcı olur. Katalog üyeliği bağlantıya ve hesaba göre değişebilir.

## Planı doğrulayın ve önizleyin

validate_tool_call önerilen argümanları çağırıcıya etkin şemaya, katalog ön koşuluna ve statik politikaya göre kontrol eder. preview_tool_call beklenen etkilerin deterministik açıklamasını ekler. Bu araçların hiçbiri hedefi çağırmaz, kuyruk yazmaz veya onay almaz.

## Statik kabul sınırı

compile_invocation_plan en fazla 12 önerilen çağrıyı inceler; doğrulama sonuçları, önizlemeler, engeller ve durma koşullarını döndürür. Bu bir kuru denemedir: çağrıları çalıştırmaz, işi kuyruğa almaz veya yürütme yetkisi vermez.

## Yürütme sonrası koşulları okuyun

execute_plan ayrı bir işlemdir. Bağımsız olarak sunulan bir ila sekiz salt okunur aracı sınırlı bir grupta çalıştırabilir. Hesap Modu aynı depodaki bağlamaları ve birleştirmeleri destekleyebilir; Gateway anlık görüntü modu bağlama veya birleştirme olmadan bağımsız okumaları destekler.

Yürütmeden sonra her adımı, all_ok, requested_output_complete değerini ve varsa kısmi kaynak işaretlerini inceleyin. Başarılı bir plan önizlemesi yürütme kanıtı değildir; tamamlanan grup da istenen her alanın döndüğünü kanıtlamaz.

> **Yüzey:** `cross-surface` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-07
