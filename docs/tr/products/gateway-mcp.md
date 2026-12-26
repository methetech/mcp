# Me the Tech MCP Geçidi ve Çift MCP Mimarisi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr  
> **İngilizce Sürüm:** [https://mcp.methe.tech/](../../en/products/gateway-mcp.md)  
> **MCP `doc_id`:** `gateway-mcp` · **Koleksiyon:** `products` · **Güncelleme:** 2026-12-26

Me the Tech MCP Gateway, desteklenen yapay zeka istemcilerini yetkili GDP yüzeylerine bağlar. Yerel makinedeki işi GDP Desktop yürütür.

---

Gateway; desteklenen istemciler için kimlik, yetkilendirme, araç keşfi ve yönlendirmeyi yönetir. Bir istek kod depolarınıza, terminale veya başka bir yerel kaynağa ulaştığında işi GDP Desktop yürütür ve sizin belirlediğiniz yerel politika uygulanır.

## İki Ayrı MCP Uç Noktası

Me the Tech, net bir güvenlik sınırı ile amacına özel iki MCP sunucusu işletir:

1. **Halka Açık Dokümantasyon ve Bilgi MCP’si (`https://mcp.methe.tech`)** — Kimlik doğrulama gerektirmez, tamamen salt okunurdur ve 3 GDP standardı araçla (`inspect_methetech`, `search_docs`, `read_docs`) statik kenar (edge) indeksleri üzerinden milisaniye altında çalışır. Herhangi bir MCP istemcisi (ChatGPT, Claude, Cursor, Codex, Antigravity, Gemini CLI) doğrudan bağlanıp Me the Tech dokümantasyonunu, Yardım Merkezi rehberlerini, 88 araçlık GDP Tool Atlas’ını, AI istemci entegrasyonlarını, fiyatlandırmayı, sürüm notlarını, tüm sayfa SSS’lerini, felsefeyi, hizmetleri ve Me the Tech Feed’deki 142 açık kaynak MIT ajan artefaktını sorgulayabilir.
2. **Git Diff Patcher (GDP) Çalıştırma MCP’si (`https://mcp.methe.tech/gdp/mcp`)** — OAuth 2.1 ile hesaba bağlı yerel çalışma alanı kontrol düzlemidir; yapay zekâ istemcilerini Windows, macOS ve Linux üzerindeki yetkili kod depolarına, Patch Doctor ön kontrollerine, yalıtımlı terminal komutlarına, seçici Git yayınına, eklentisiz yerel uygulamalara (`local_app`), yerel modellere (`local_model`) ve açıkça onaylanmış bulut bağlantılarına bağlar.

## Hızlı Bağlantılar

- Halka Açık Dokümantasyon MCP Uç Noktası: `https://mcp.methe.tech`
- GDP Çalıştırma MCP Uç Noktası: `https://mcp.methe.tech/gdp/mcp`
- GDP Ürün Özeti: [mcp.methe.tech/tr/gdp](https://mcp.methe.tech/tr/gdp)
- GDP İndirme (Windows, macOS, Linux): [mcp.methe.tech/gdp/indir](https://mcp.methe.tech/gdp/indir)
- GDP Fiyatlandırma ve Planlar: [mcp.methe.tech/gdp/fiyatlandirma](https://mcp.methe.tech/gdp/fiyatlandirma)
- GDP ile AI Ekosistemi (ChatGPT, Codex, Claude, Gemini, Antigravity): [mcp.methe.tech/gdp/ile](https://mcp.methe.tech/gdp/ile)
- GDP Web Çalışma Alanı: [gdp.methe.tech](https://gdp.methe.tech/)
- Me the Tech Feed (142 MIT Ajan Artefaktı): [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- Açık Bilgi Deposu: [github.com/methetech/mcp](https://github.com/methetech/mcp)

## Sıkça Sorulan Sorular

mcp.methe.tech barındırılan MCP Geçidi, yerel stdio MCP farkı, OAuth güvenliği ve yönlendirme mimarisi.

### mcp.methe.tech Me the Tech ekosisteminde tam olarak ne görev üstlenir?

mcp.methe.tech, Me the Tech ürünlerinin barındırılan Model Context Protocol (MCP) Geçidi ve koordinasyon yüzeyidir. Desteklenen yapay zeka istemcilerini OAuth ile doğrular, yetkili çalışma alanlarını çözümler ve yerel makine işini kendisi yürütmeden araç çağrılarını doğru hedefe yönlendirir.

### mcp.methe.tech gibi barındırılan bir MCP Geçidi yerel stdio MCP sunucusundan nasıl ayrılır?

Yerel stdio MCP sunucuları yalnızca aynı bilgisayar üzerinde çalışan ve yerel alt süreç başlatabilen istemcilerle çalışır. Barındırılan uzak MCP Geçidi ise ChatGPT veya Claude uzak bağlayıcısı gibi bulut istemcilerinin HTTPS ve OAuth üzerinden güvenle bağlanıp yerel işi GDP Desktop düğümüne aktarmasını sağlar.

### Bir yapay zeka istemcisini mcp.methe.tech adresine bağlamak tüm bilgisayarımı açar mı?

Hayır. mcp.methe.tech Gateway bilgisayarınızın yerini almaz ve sınırsız dosya sistemi, terminal veya Git yetkisi vermez. Yerel işlemler yalnızca GDP Desktop cihazınız bağlı olduğunda, ilgili çalışma alanı yetkilendirildiğinde ve yerel politikanız izin verdiğinde çalışır.

### Şu anda mcp.methe.tech ile hangi yapay zeka istemcileri çalışır?

GDP sağlayıcıdan bağımsızdır: uyumlu uzak MCP istemcileri OAuth ile aynı https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır. ChatGPT ve Claude yalnızca örnektir. İstemcinizin uzak MCP ve yetkilendirme akışını desteklemesi gerekir; kendi kurulum talimatlarını izleyin.

### mcp.methe.tech üzerinde OAuth oturumları ve erişim anahtarları nasıl korunur?

Yetkilendirme tarayıcı tabanlı OAuth ile sunulan Desktop veya hesaba bağlı bağlantı akışından tamamlanır. Erişim anahtarlarını URL’ye ya da sohbete yazmayın. Her oturum izinli araçlarla sınırlıdır; hesaba bağlı oturumları hesap ayarlarından yönetebilirsiniz.

### mcp.methe.tech birden fazla bilgisayar veya çalışma alanı arasında yönlendirme yapabilir mi?

Evet. Hesabınıza birden fazla GDP Desktop cihazı veya çalışma alanı bağlıysa istemcinizde hedef cihaz ve çalışma alanı açıkça seçilir; istekler yanlış makineye gitmez.

### Gateway düşük gecikmeli iletim ile dayanıklı kuyruk dengesini nasıl yönetir?

Uygun yerel GDP düğümü müsait kapasiteye sahipken hızlı hedefli iletim, düğüm meşgul veya çevrimdışı olduğunda ise dayanıklı kuyruk ve yoklama devreye girer. Kuyruğa alınmış bir iş asla tamamlanmış kanıt sayılmaz.

### mcp.methe.tech üzerinde bugün canlı olan nedir, planlanan nedir?

Git Diff Patcher (GDP) ve canlı üretim MCP uç noktası (/gdp/mcp) bugün aktiftir. Ekosistemdeki diğer bağlayıcılar canlı doğrulama ile yayınlanana kadar açıkça planlanan olarak işaretlenir.
