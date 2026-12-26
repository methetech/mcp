# GDP MCP Uç Noktası ve OAuth 2.1 Bağlantı Sözleşmesi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp/mcp  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/mcp](../../en/reference/gdp-mcp-endpoint.md)  
> **MCP `doc_id`:** `gdp-mcp-endpoint` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

https://mcp.methe.tech/gdp/mcp uç noktası için 4 adımlı OAuth 2.1 bağlantı sözleşmesi, güven sınırları ve uç nokta SSS.

---

Tüm barındırılan GDP MCP entegrasyonları tek bir ortak HTTPS uç noktasını kullanır: **`https://mcp.methe.tech/gdp/mcp`**

## 4 Adımlı Bağlantı Sözleşmesi

### 1. Uyumlu Bir MCP İstemcisi Kullanın
Yapay zekâ istemcinizde uzak MCP sunucusu veya bağlayıcısı ekleme ayarlarını bulun. GDP için ortak `https://mcp.methe.tech/gdp/mcp` uç noktasını ekleyip yetkilendirmeyi başlatın. İstemci uzak MCP ve OAuth 2.1 akışını desteklemelidir.

### 2. Bağlantıyı Yetkilendirin
GDP Free ile giriş yapmadan yerel çalışabilirsiniz. Uzak bağlantı için tarayıcıdaki yetkilendirme ekranını izleyin: kurulu uygulamada yerel yetkilendirmeyi tamamlamak için **GDP Desktop ile Bağlan** seçeneğini kullanın veya hesaba bağlı erişim için Me the Tech hesabınızla oturum açın. Erişim anahtarlarını asla URL’ye yazmayın veya sohbete yapıştırmayın.

### 3. Kullanılabilir Yüzeyi İnceleyin
Yetkilendirmeden sonra yapay zekâ istemcinize dönüp konuşma için GDP’yi etkinleştirin. Araçlar görünmüyorsa MCP keşfini yenileyin. İstemcinizin keşfettiği araçlar yetkili bağlantı bağlamınıza ve yerel politikanıza bağlıdır.

### 4. Yerel Çalışma Bağlamını Belirleyin
GDP Desktop / Node’un çalıştığından ve hedef deponun onaylı olduğundan emin olun. Ardından `list_gdp_nodes` / `select_gdp_node` ile tam cihaz ve çalışma alanını seçin, salt okunur durum kontrolüyle başlayın.

## Güven ve Yetki Katmanları

1. **Yapay Zekâ İstemcisi (Niyet ve İstek):** Yetkili bir oturumda izin verilen GDP araçlarını talep eder.
2. **MCP Geçidi (Kimlik ve Yönlendirme):** Kimliği, hedef bağlamı ve sınırlandırılmış iletimi koordine eder.
3. **GDP Desktop / Node (Yerel Politika):** Uygun yerel işlere onay ve otomasyon politikanızı uygular.
4. **Kanıt (Doğrulanmış Sonuç):** Yapılandırılmış çıktılar ve makbuzlar gerçekten ne olduğunu gösterir.

## Sıkça Sorulan Sorular

Uyumlu yapay zeka istemcilerini ortak GDP MCP uç noktasına bağlama, OAuth sorun giderme, araç keşfi ve protokol güvenliği.

### Yapay zeka istemcimi GDP MCP uç noktasına nasıl bağlarım?

Uyumlu yapay zeka istemcinizin uzak MCP ayarlarına https://mcp.methe.tech/gdp/mcp adresini ekleyin ve tarayıcıdaki yetkilendirmeyi izleyin. Continue in GDP Desktop sunuluyorsa kurulu uygulamada yetkilendirmeyi tamamlayın; hesaba bağlı erişimde Desktop’a bağladığınız hesabı kullanın. Uyumlu tüm istemciler aynı uç noktayı kullanır. Erişim anahtarlarını URL’ye veya sohbete yazmayın.

### ChatGPT ile Claude / Claude Desktop bağlantısı arasında nasıl bir fark vardır?

ChatGPT kendi uzak MCP bağlayıcı ayarlarını, Claude ve Claude Desktop ise Anthropic uzak MCP bağlayıcı akışını kullanır. Her ikisi de aynı https://mcp.methe.tech/gdp/mcp uç noktasını, tarayıcıdaki yetkilendirmeyi ve yerel GDP Desktop politika sınırını kullanır. İstemciye özel kurulum ve sunulan yetkilendirme seçenekleri farklı olabilir.

### /gdp/mcp adresini tarayıcıda açınca neden JSON-RPC yerine bilgi sayfası görünüyor?

/gdp/mcp uç noktası HTTP metoduna ve Accept başlığına göre içerik sunar. Tarayıcı GET istekleri okunabilir bağlantı belgelerini döner; MCP istemcilerinin gönderdiği POST JSON-RPC istekleri ise canlı protokol çalışma zamanına ulaşır.

### Bağlı istemcim neden Tool Atlas sayfasındaki tüm araçları listelemiyor?

Tool Atlas genel GDP ürün kataloğudur. OAuth sonrasında canlı MCP keşfiyle yetkili oturumunuz, kullanılabilir GDP Desktop cihazınız ve seçili çalışma alanınız için sunulan araçları görün. Bir aracın görünmesi yürütme izni garantisi değildir.

### OAuth tamamlandığı halde depo araçları görünmüyor veya çalışmıyorsa neyi kontrol etmeliyim?

GDP Desktop’ın çalıştığını, sunulan yetkilendirme akışının tamamlandığını, hedef deponun onaylandığını ve istemcide doğru cihaz ile çalışma alanının seçildiğini doğrulayın. Bağlı hesabı yalnızca hesaba bağlı erişimde kontrol edin. Araçlar eksikse keşfi yenileyin.

### Yama isteğim neden hemen uygulanmak yerine kuyrukta görünüyor?

Kuyruk durumu yerel iletim veya yürütme kanıtı değildir. İstek paylaşılan kapasiteyi, yönlendirmeyi, cihazın kullanılabilirliğini, yerel onayı ya da önceki çakışan işlemi bekleyebilir. Yeniden denemeden önce tam işlem durumunu ve GDP Desktop gelen kutusunu inceleyin.

### MCP istemcisinde süresi dolan OAuth oturumunu veya 401 hatasını nasıl düzeltirim?

İstemci ayarlarınızdan uzak MCP bağlayıcısını kaldırıp yeniden yetkilendirin; böylece taze bir OAuth belirteci temiz biçimde alınır. Eski token kopyalamayın ve uç nokta URL adresine parametre eklemeyin.

### /gdp/mcp uç noktası yerel dosya sistemime sınırsız erişim kazanır mı?

Hayır. Barındırılan uç nokta yalnızca kimlik doğrulama, araç keşfi ve sınırlandırılmış yönlendirmeyi yürütür. Dosya okuma, yama uygulama, terminal çalıştırma ve Git yayını tamamen GDP Desktop yerel sınırları altındadır.
