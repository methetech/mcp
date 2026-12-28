# Me the Tech MCP Geçidi ve Çift MCP Mimarisi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr  
> **İngilizce Sürüm:** [https://mcp.methe.tech/](../../en/products/gateway-mcp.md)  
> **MCP `doc_id`:** `gateway-mcp` · **Koleksiyon:** `products` · **Güncelleme:** 2026-12-26

Me the Tech MCP Gateway, desteklenen yapay zeka istemcilerini yetkili GDP yüzeylerine bağlar. Yerel makinedeki işi GDP Desktop yürütür.

---

Gateway; desteklenen istemciler için kimlik, yetkilendirme, araç keşfi ve yönlendirmeyi yönetir. Bir istek kod depolarınıza, terminale veya başka bir yerel kaynağa ulaştığında işi GDP Desktop yürütür ve sizin belirlediğiniz yerel politika uygulanır.

## İki Ayrı MCP Uç Noktası

Me the Tech, net bir güvenlik sınırı ile amacına özel iki MCP sunucusu işletir:

1. **Halka Açık Dokümantasyon ve Bilgi MCP’si (`https://mcp.methe.tech`)** — Hesap doğrulaması gerektirmez; salt okunur bilgi araçları (`inspect_methetech`, `search_docs`, `read_docs`) iki dilli indekslenmiş kamusal dokümantasyon, Yardım Merkezi, GDP Tool Atlas, entegrasyonlar, fiyatlandırma, sürüm notları, hizmetler, SSS ve Feed artefaktlarını sunar. Güncel kapsamı doğrulamak için yayındaki korpus parmak izini ve kataloğu inceleyin.
2. **Git Diff Patcher (GDP) Çalıştırma MCP’si (`https://mcp.methe.tech/gdp/mcp`)** — OAuth 2.1 ile hesaba bağlı çalışma alanı kontrol düzlemi; uyumlu istemcileri onaylı depolara, Patch Doctor’a, yalıtımlı kontrollere, seçici Git yayınına, tipli yerel uygulama araçlarına, Ollama çıkarımına ve yetkili bulut/web hizmetlerine bağlar. İşlem öncesinde canlı araçları, hedef yetkisini ve düğüm hazırlığını doğrulayın.

## Arayın, okuyun ve yanıt kanıtını doğrulayın

Kamusal MCP sıralanmış kaynakları getirir; dil modeli çalıştırmaz veya tek başına yanıt üretmez. `search_docs` ile Türkçe veya İngilizce soru sorun, doğru dili seçin ve ilgili alıntıları `read_docs` ile okuyun. Doküman adresini ve tarihini belirtin; bölüm kimlikleri MCP erişim işaretçisidir, web sitesi bağlantısı garantisi değildir. Yeterince ilgili sonuç bulunmaması yokluğun kanıtı değildir. [Kamusal bilgi kılavuzuna](https://methe.tech/yardim/gdp/resmi-kamusal-bilgileri-ve-guncellemeleri-bulmak/) bakın.

## Hızlı Bağlantılar

- Halka Açık Dokümantasyon MCP Uç Noktası: `https://mcp.methe.tech`
- GDP Çalıştırma MCP Uç Noktası: `https://mcp.methe.tech/gdp/mcp`
- GDP Ürün Özeti: [mcp.methe.tech/tr/gdp](https://mcp.methe.tech/tr/gdp)
- GDP İndirme (Windows, macOS, Linux): [mcp.methe.tech/gdp/indir](https://mcp.methe.tech/gdp/indir)
- GDP Fiyatlandırma ve Planlar: [mcp.methe.tech/gdp/fiyatlandirma](https://mcp.methe.tech/gdp/fiyatlandirma)
- GDP ekosistem entegrasyon rehberleri: [mcp.methe.tech/gdp/ile](https://mcp.methe.tech/gdp/ile)
- GDP Web Çalışma Alanı: [gdp.methe.tech](https://gdp.methe.tech/)
- Me the Tech Feed (142 MIT Ajan Artefaktı): [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- Açık Bilgi Deposu: [github.com/methetech/mcp](https://github.com/methetech/mcp)

## Sıkça Sorulan Sorular

mcp.methe.tech barındırılan MCP Geçidi, yerel stdio MCP farkı, OAuth güvenliği ve yönlendirme mimarisi.

### mcp.methe.tech Me the Tech ekosisteminde tam olarak ne görev üstlenir?

Kök https://mcp.methe.tech kimlik doğrulaması gerektirmeyen salt okunur kamusal dokümantasyon MCP'sidir. Ayrı https://mcp.methe.tech/gdp/mcp uç noktası OAuth ile doğrulanan GDP yürütme geçididir. Yalnızca yetkili GDP yürütme istekleri onaylı cihaz ve çalışma alanlarına yerel politika altında yönlendirilir.

### mcp.methe.tech gibi barındırılan bir MCP Geçidi yerel stdio MCP sunucusundan nasıl ayrılır?

Yerel stdio MCP sunucuları yalnızca aynı bilgisayar üzerinde çalışan ve yerel alt süreç başlatabilen istemcilerle çalışır. Barındırılan uzak MCP Geçidi ise ChatGPT veya Claude uzak bağlayıcısı gibi bulut istemcilerinin HTTPS ve OAuth üzerinden güvenle bağlanıp yerel işi GDP Desktop düğümüne aktarmasını sağlar.

### Bir yapay zeka istemcisini mcp.methe.tech adresine bağlamak tüm bilgisayarımı açar mı?

Hayır. mcp.methe.tech Gateway bilgisayarınızın yerini almaz ve sınırsız dosya sistemi, terminal veya Git yetkisi vermez. Yerel işlemler yalnızca GDP Desktop cihazınız bağlı olduğunda, ilgili çalışma alanı yetkilendirildiğinde ve yerel politikanız izin verdiğinde çalışır.

### Şu anda mcp.methe.tech ile hangi yapay zeka istemcileri çalışır?

GDP sağlayıcıdan bağımsızdır: uyumlu uzak MCP istemcileri OAuth ile aynı https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır. ChatGPT ve Claude yalnızca örnektir. İstemcinizin uzak MCP ve yetkilendirme akışını desteklemesi gerekir; kendi kurulum talimatlarını izleyin.

### mcp.methe.tech üzerinde OAuth oturumları ve erişim anahtarları nasıl korunur?

GDP yürütme uç noktası /gdp/mcp, Desktop veya hesaba bağlı yetki için tarayıcı tabanlı OAuth kullanır. Erişim anahtarlarını URL’ye veya sohbete yazmayın. Kök kamusal dokümantasyon uç noktası OAuth veya hesap gerektirmez; hesap, cihaz veya yerel yürütme erişimi vermez.

### mcp.methe.tech birden fazla bilgisayar veya çalışma alanı arasında yönlendirme yapabilir mi?

Evet. Hesabınıza birden fazla GDP Desktop cihazı veya çalışma alanı bağlıysa istemcinizde hedef cihaz ve çalışma alanı açıkça seçilir; istekler yanlış makineye gitmez.

### Gateway düşük gecikmeli iletim ile dayanıklı kuyruk dengesini nasıl yönetir?

Uygun yerel GDP düğümü müsait kapasiteye sahipken hızlı hedefli iletim, düğüm meşgul veya çevrimdışı olduğunda ise dayanıklı kuyruk ve yoklama devreye girer. Kuyruğa alınmış bir iş asla tamamlanmış kanıt sayılmaz.

### mcp.methe.tech üzerinde bugün canlı olan nedir, planlanan nedir?

Halka açık Docs MCP ve kimlik doğrulamalı GDP Execution MCP ayrı yayın yüzeyleridir. Kök adres yalnızca kamusal dokümantasyon, /gdp/mcp ise yetkili GDP yürütme araçlarını sunar. Diğer entegrasyonlar bağımsız doğrulanmış yayın durumlarıyla belirtilmelidir.

### GDP düğümü çevrimdışıysa veya araç bu rotada yürütülemiyorsa ne olur?

Hesaba bağlı kataloğun görülebilmesi düğüm erişimi veya yürütme yetkisi anlamına gelmez. Sıraya alınma da tamamlanma değildir. inspect_server, inspect_authority ve inspect_tool ile kesin rota ve önkoşulları inceleyin; sonuç belirsizse aynı işlemi yeniden göndermeyin.
