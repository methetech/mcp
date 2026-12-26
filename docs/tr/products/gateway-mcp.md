# Me the Tech MCP Geçidi ve Çift MCP Mimarisi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr  
> **İngilizce Sürüm:** [https://mcp.methe.tech/](../../en/products/gateway-mcp.md)  
> **MCP `doc_id`:** `gateway-mcp` · **Güncelleme:** 2026-12-26

Me the Tech MCP Gateway, desteklenen yapay zeka istemcilerini yetkili GDP yüzeylerine bağlar. Yerel makinedeki işi GDP Desktop yürütür.

---

Gateway; desteklenen istemciler için kimlik, yetkilendirme, araç keşfi ve yönlendirmeyi yönetir. Bir istek kod depolarınıza, terminale veya başka bir yerel kaynağa ulaştığında işi GDP Desktop yürütür ve sizin belirlediğiniz yerel politika uygulanır.

## İki Ayrı MCP Uç Noktası

Me the Tech, net bir güvenlik sınırı ile amacına özel iki MCP sunucusu işletir:

1. **Halka Açık Dokümantasyon ve Bilgi MCP’si (`https://mcp.methe.tech`)** — Kimlik doğrulama gerektirmez, tamamen salt okunurdur ve 3 GDP standardı araçla (`inspect_methetech`, `search_docs`, `read_docs`) statik kenar (edge) indeksleri üzerinden milisaniye altında çalışır. Herhangi bir MCP istemcisi (ChatGPT, Claude, Cursor, Codex, Antigravity) doğrudan bağlanıp Me the Tech dokümantasyonunu, Yardım Merkezi rehberlerini, felsefeyi, ürün mimarisini, hizmetleri, SSS’yi, kanonik EN/TR bağlantıları ve Me the Tech Feed’deki 142 açık kaynak MIT ajan artefaktını sorgulayabilir.
2. **Git Diff Patcher (GDP) Çalıştırma MCP’si (`https://mcp.methe.tech/gdp/mcp`)** — OAuth ile hesaba bağlı yerel çalışma alanı kontrol düzlemidir; yapay zekâ istemcilerini Windows, macOS ve Linux üzerindeki yetkili kod depolarına, Patch Doctor ön kontrollerine, yalıtımlı terminal komutlarına, seçici Git yayınına, eklentisiz yerel uygulamalara (`local_app`), yerel modellere (`local_model`) ve açıkça onaylanmış bulut bağlantılarına bağlar.

## Hızlı Bağlantılar

- Halka Açık Dokümantasyon MCP Uç Noktası: `https://mcp.methe.tech`
- GDP Çalıştırma MCP Uç Noktası: `https://mcp.methe.tech/gdp/mcp`
- GDP Ürün Özeti: [mcp.methe.tech/tr/gdp](https://mcp.methe.tech/tr/gdp)
- GDP İndirme (Windows, macOS, Linux): [mcp.methe.tech/gdp/indir](https://mcp.methe.tech/gdp/indir)
- GDP Web Çalışma Alanı: [gdp.methe.tech](https://gdp.methe.tech/)
- Me the Tech Feed (142 MIT Ajan Artefaktı): [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- Açık Bilgi Deposu: [github.com/methetech/mcp](https://github.com/methetech/mcp)
