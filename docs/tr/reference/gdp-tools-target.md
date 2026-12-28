# GDP Araçları: DÜĞÜM, KİMLİK VE POLİTİKA (13 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-target.md)  
> **MCP `doc_id`:** `gdp-tools-target` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

DÜĞÜM, KİMLİK VE POLİTİKA grubundaki 13 GDP aracı: list_gdp_nodes, select_gdp_node, get_selected_gdp_node, inspect_caller_identity, inspect_server, search_tools, inspect_tool, inspect_authority, inspect_limits, explain_policy_decision, validate_tool_call, preview_tool_call, compile_invocation_plan.

---

GDP Tool Atlas grubu **DÜĞÜM, KİMLİK VE POLİTİKA** kapsamındaki **13 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## list_gdp_nodes

Oturumdaki hesaba bağlı en fazla 100 aktif GDP Desktop cihazını, çalışma alanı kimliklerini ve çevrimiçi durumlarını listeler.

- **Politika Sınırı:** Yalnızca barındırılan kontrol düzlemi okuması yapar; yerel dosya yollarını veya kimlik bilgilerini açmaz, yerel iş kuyruklamaz.
- **Girdiler:** İsteğe bağlı: düğüm sağlık ayrıntıları için include_diagnostics (boolean).
- **Çıktılar:** node_id, cihaz etiketleri, çevrimiçi durumu ve çalışma alanı kimliklerini içeren düğüm listesi.
- **İş Akışı Rolü:** Çok cihazlı oturumlarda hangi GDP Desktop makinesinin çevrimiçi olduğunu görmek için ilk adım.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## select_gdp_node

Aktif MCP sohbetini hesabınıza ait kesin bir GDP Desktop cihazı ve çalışma alanına bağlar; gerektiğinde imzalı yürütme bağlamı üretir.

- **Politika Sınırı:** İptal edilmiş, çevrimdışı veya başka hesaba ait düğümlerde kapalı hata verir; seçim tek başına dosya yazma veya çalıştırma yetkisi vermez.
- **Girdiler:** Zorunlu: node_id. İsteğe bağlı: workspace_id, create_execution_context (boolean).
- **Çıktılar:** Aktif düğüm/çalışma alanı eşleşmesi, yönlendirme zorunluluğu durumu ve isteğe bağlı imzalı execution_context.
- **İş Akışı Rolü:** Çok düğümlü yapılarda depo okumadan veya yama göndermeden önce hedef yönlendirmesini sabitler.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## get_selected_gdp_node

Geçerli güvenilir MCP sohbeti için kayıtlı aktif GDP düğümünü ve çalışma alanı seçimini gösterir.

- **Politika Sınırı:** Salt okunur barındırılan sorgudur; sohbet kimliği sunucu tarafından doğrulanır, model girdisine güvenmez.
- **Girdiler:** Zorunlu parametre gerektirmez.
- **Çıktılar:** Aktif node_id, workspace_id, seçim durumu ve yönlendirme zorunluluğu bilgisi.
- **İş Akışı Rolü:** Hassas okuma veya yazma adımlarından önce doğru makinenin seçili olduğunu doğrular.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## inspect_caller_identity

Kimliği doğrulanmış MCP istemcisinin oturum türü ve bağlantı kapsamına dair gizlilik korumalı tanılama özeti döner.

- **Politika Sınırı:** Sunucu kaynaklı salt okunur tanılamadır; ham OAuth anahtarları, hesap ve cihaz kimlikleri asla dönülmez.
- **Girdiler:** Zorunlu parametre gerektirmez.
- **Çıktılar:** Kimlik doğrulama modu, çağırıcı kapsam sınıfı ve gizli bilgi içermeyen oturum özeti.
- **İş Akışı Rolü:** Erişim hatası alındığında OAuth oturum kapsamını ve istemci kimliğini doğrulamak için kullanılır.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## inspect_server

GDP MCP sunucu kimliğini, protokol yeteneklerini, bağlı Desktop durumunu, etkin katalog özetini ve sınırlarını raporlar.

- **Politika Sınırı:** Yalnızca üst veri okur; depo işlemi yürütmez veya çalışma alanı durumunu değiştirmez.
- **Girdiler:** Zorunlu parametre gerektirmez.
- **Çıktılar:** Sunucu sürümü, protokol yetenekleri, düğüm bağlantı durumu, katalog SHA-256 özeti ve çalışma limitleri.
- **İş Akışı Rolü:** Otomatik araç planlarının başında katalog özetini ve sunucu yeteneklerini netleştirir.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## search_tools

Mevcut oturuma açık olan araçları ad, açıklama veya parametre anahtar kelimelerine göre arar ve sıralar.

- **Politika Sınırı:** Yalnızca çağırıcıya açık araçlar üzerinde salt okunur arama yapar; gizli araçları açmaz veya izin değiştirmez.
- **Girdiler:** Zorunlu: query. İsteğe bağlı: max_results, min_score, precision_mode, related_queries, response_mode.
- **Çıktılar:** Alaka puanına göre sıralanmış araç adları ve kısa yetenek özetleri.
- **İş Akışı Rolü:** Yapay zeka istemcilerinin araç adı tahmin etmek yerine doğru uzman aracı bulmasını sağlar.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## inspect_tool

Çağırıcının listesindeki tek bir aracın tam giriş/çıkış şemasını, davranış notlarını ve erişilebilirliğini döner.

- **Politika Sınırı:** Salt okunur şema incelemesidir; hedef aracı çalıştırmaz veya yürütme onayı vermez.
- **Girdiler:** Zorunlu: name (tam araç adı).
- **Çıktılar:** Tanımlı JSON parametre şeması, zorunlu alanlar, kısıtlar ve erişilebilirlik üst verisi.
- **İş Akışı Rolü:** execute_plan veya manage_azure_vms gibi kapsamlı araçları çağırmadan önce kesin şemayı gösterir.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## inspect_authority

Tek bir araç için kurulum, görünürlük, statik politika, açık depo hazırlığı ve kullanıcı onay katmanlarını ayrı ayrı gösterir.

- **Politika Sınırı:** Yalnızca tanılama okuması yapar; bir aracın neden açık veya engelli olduğunu gösterir, yetki yükseltmez.
- **Girdiler:** Zorunlu: name. İsteğe bağlı: repo_id.
- **Çıktılar:** Görünürlük, politika kuralı, hedef depo hazırlığı ve onay durumunu ayıran yetki kırılımı.
- **İş Akışı Rolü:** Bir araç yerel politikaya takıldığında eksik olan ön koşulu net olarak tespit eder.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## inspect_limits

Sunucunun gizli olmayan veri boyutu sınırlarını, tarama üst limitlerini ve isteğe bağlı tek bir aracın çalışma sınıfı limitlerini döner.

- **Politika Sınırı:** Salt okunur limit bilgisi sunar; veri boyutu, hız veya yürütme sınırlarını aşma yetkisi vermez.
- **Girdiler:** İsteğe bağlı: araca özel limit dökümü için name.
- **Çıktılar:** Veri boyutu üst sınırları, eşzamanlılık limitleri, tarama sınırları ve yürütme kısıtları.
- **İş Akışı Rolü:** Toplu okuma, görsel veya yama boyutlarını sınırlar içinde tutmak için çağrı öncesi referans verir.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## explain_policy_decision

Belirli bir araç isteğinin statik görünürlük, yerel düğüm politikası ve hedef depo ön koşullarını karşılayıp karşılamadığını açıklar.

- **Politika Sınırı:** Danışman nitelikte salt okunur kontroldür; onay almaz, aracı çalıştırmaz veya yürütme garantisi vermez.
- **Girdiler:** Zorunlu: name. İsteğe bağlı: repo_id.
- **Çıktılar:** İzin/onay/ret değerlendirmesi, gerekçeli politika maddeleri ve hedef ön koşul sonucu.
- **İş Akışı Rolü:** Büyük yazma veya orkestrasyon yükleri hazırlamadan önce politika uygunluğunu kontrol eder.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## validate_tool_call

Önerilen bir MCP araç çağrısını JSON şemasına, katalog özetine, statik politikaya ve açık depo hedefine karşı önceden doğrular.

- **Politika Sınırı:** Kesin kuru denetleyicidir; hedef aracı çalıştırmaz, iş kuyruklamaz veya onay yetkisi vermez.
- **Girdiler:** Zorunlu: name. İsteğe bağlı: arguments (nesne), catalog_sha256.
- **Çıktılar:** Doğrulama geçer/kalır sonucu, şema uyumsuzlukları ve politika/hedef ön koşul bulguları.
- **İş Akışı Rolü:** submit_patch gibi yazma araçlarını çağırmadan önce hatalı argüman veya hedef uyuşmazlığını yakalar.
- **Kullanım rehberi:** MCP çağrısını çalıştırmadan önce kontrol edin (`help-mcp-flight-deck`)

## preview_tool_call

Önerilen bir araç çağrısının etkileyeceği kapsam ve beklenen yan etkiler için deterministik statik önizleme üretir.

- **Politika Sınırı:** Yan etkisiz simülasyondur; kuyruk veya günlüğe yazmaz, öngörülen etkinin gerçekleştiğini iddia etmez.
- **Girdiler:** Zorunlu: name. İsteğe bağlı: arguments (nesne), catalog_sha256.
- **Çıktılar:** Doğrulama durumu, öngörülen etki sınıfı, etkilenecek kapsam özeti ve gereken onay kapıları.
- **İş Akışı Rolü:** Yüksek etkili işlemlerden önce hem insan hem ajan için açık etki önizlemesi sunar.
- **Kullanım rehberi:** MCP çağrısını çalıştırmadan önce kontrol edin (`help-mcp-flight-deck`)

## compile_invocation_plan

En fazla 12 önerilen araç çağrısını birlikte kuru çalıştırarak adım bazlı doğrulama, önizleme, engel ve durma koşullarını döner.

- **Politika Sınırı:** Salt okunur planlama kapısıdır; hiçbir adımı yürütmez, kuyruğa almaz veya ön yetki vermez.
- **Girdiler:** Zorunlu: calls (1-12 araç çağrısı dizisi). İsteğe bağlı: catalog_sha256, goal.
- **Çıktılar:** Çok adımlı doğrulama raporu, adım önizlemeleri, tespit edilen engeller ve durma kuralları.
- **İş Akışı Rolü:** Ayrıca yetkilendirilecek yürütmeden önce tanımlı gereksinimleri ve engelleri denetler; çalışma başarısını kanıtlamaz.
- **Kullanım rehberi:** MCP çağrısını çalıştırmadan önce kontrol edin (`help-mcp-flight-deck`)
