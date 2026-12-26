# Me the Tech — Açık Bilgi Tabanı ve Halka Açık MCP Dokümantasyonu

> **Türkçe** · [English version → `README.md`](./README.md) · [`llms.txt`](./llms.txt) · [MIT Lisansı](./LICENSE)

Bu depo, **[methe.tech](https://methe.tech/tr)** web sitesinin ve kimlik doğrulamasız **[Me the Tech Public Docs MCP Sunucusu](https://mcp.methe.tech/tr)**’nun (`https://mcp.methe.tech`) arkasındaki eksiksiz, kısaltılmamış ve sürümlenmiş iki dilli bilgi tabanıdır. Windows/macOS/Linux platform notlarıyla tüm Yardım Merkezi rehberleri, **88 GDP MCP aracının tam sözleşmesi**, **10 AI istemci entegrasyon rehberi**, detaylı fiyatlandırma ve sürüm geçmişi, tüm hizmet alanları ve **sitenin tamamındaki sayfa bazlı SSS’lerin %100’ü** canlıyı besleyen aynı kaynaktan deterministik olarak derlenir.

---

## İki Ayrı Me the Tech MCP Sunucusu (Güvenlik Sınırı)

| MCP Sunucusu | Uç Nokta (URL) | Kimlik Doğrulama | Amaç |
| --- | --- | --- | --- |
| **Me the Tech Public Docs MCP** *(bu depo)* | `https://mcp.methe.tech` | **Yok** (sıfır giriş, salt okunur) | 157 TR + 157 EN dokümanın tamamını ve yayınlanmış 142 MIT Feed v1.0.0 artefaktını herhangi bir yapay zekâ istemcisinden hesap açmadan sorgulamak. |
| **Git Diff Patcher (GDP) Çalıştırma MCP’si** | `https://mcp.methe.tech/gdp/mcp` | **OAuth 2.1 / Hesap + Yerel GDP Node** | Yapay zekâ istemcilerini kendi bilgisayarınızdaki yetkili kod depolarına, Patch Doctor’a, çekirdek yalıtımlı terminale, eklentisiz yerel uygulamalara (Blender), yerel modellere ve onaylı Cloudflare/GCP/Azure bağlantılarına bağlamak. |

---

## Herhangi Bir Yapay Zekâ İstemcisini Public Docs MCP’ye Bağlama (`https://mcp.methe.tech`)

Hesap, API anahtarı veya yerel kurulum gerekmez. Streamable HTTP destekli herhangi bir MCP istemcisini `https://mcp.methe.tech` adresine bağlamanız yeterli:

### Genel MCP JSON (Cursor, Antigravity, Windsurf, Claude Desktop/Code)
```json
{
  "mcpServers": {
    "methetech-docs": {
      "url": "https://mcp.methe.tech"
    }
  }
}
```

### Codex CLI / Claude Code
```bash
# Claude Code
claude mcp add --transport http methetech-docs https://mcp.methe.tech

# Codex CLI
codex mcp add methetech-docs --url https://mcp.methe.tech
```

### `curl` ile Hızlı Canlı Test
```bash
curl -sS -X POST https://mcp.methe.tech \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

### Sunulan Salt Okunur Araçlar (3 GDP Standardı Araç)

1. **`inspect_methetech`** — Kimlik, felsefe, ürünler (Feed v1.0.0 dahil), çift MCP mimarisi, hizmetler, ekip, kanonik EN/TR site haritası ve `topic: "catalog"` ile tüm koleksiyonlar + 142 Feed artefaktını listeleme.
2. **`search_docs`** — Hızlı TR/EN + Feed çoklu sorgu araması (tek çağrıda `query` + 4 adede kadar `additional_queries` = 5 sorgu) ve tek turda arama + okuma için `include_top_docs` (0–3).
3. **`read_docs`** — Tek çağrıda 1–6 dokümanı, belirli `#section_id` bölümlerini veya Feed v1.0.0 MIT artefaktlarını sınırlı karakter bütçesi ve kısmi hata toleransıyla toplu okur.

---

## Bu Depoda Neler Var? (157 TR + 157 EN + 142 Canlı Feed Artefaktı)

| Koleksiyon | Doküman (TR / EN) | Kapsam | Giriş Noktası |
| --- | ---: | --- | --- |
| **Yardım Merkezi** | 65 / 65 | Görev odaklı giriş dizini + Windows, macOS ve Linux platform notlu 64 rehber | [`docs/tr/help/help-getting-started-index.md`](./docs/tr/help/help-getting-started-index.md) |
| **GDP Teknik Referans** | 13 / 13 | **88 araçlık tam GDP Tool Atlas**, iş akışı reçeteleri, 5 planlı fiyatlandırma matrisi, çapraz platform indirme, OAuth MCP sözleşmesi, 9 sürümlük tam değişiklik geçmişi | [`docs/tr/reference/gdp-tool-atlas-overview.md`](./docs/tr/reference/gdp-tool-atlas-overview.md) |
| **GDP ile AI Ekosistemi** | 10 / 10 | OpenAI (ChatGPT, Codex), Anthropic (Claude, Claude Code), Google (Gemini, Antigravity) kurulum, köprü ve devir rehberleri | [`docs/tr/integrations/gdp-with-ecosystem.md`](./docs/tr/integrations/gdp-with-ecosystem.md) |
| **Ürünler ve MCP Geçidi** | 6 / 6 | GDP, Feed v1.0.0, Ekobol, Akademik Analiz Platformu ve MCP Geçidi derin mimari + SSS’leri | [`docs/tr/products/products-catalog.md`](./docs/tr/products/products-catalog.md) |
| **Hizmetler ve Ticaret** | 36 / 36 | Genel Bakış + 5 Alan Merkezi + Ticaret Merkezi + 29 uzman hizmet (her biri kendi sayfa SSS’si ile) | [`docs/tr/services/services-overview.md`](./docs/tr/services/services-overview.md) |
| **Tüm Site Geneli SSS’ler** | 12 / 12 | 6 genel SSS kategorisi + **tüm 47 sayfa bazlı SSS paketi** + **tüm 10 AI entegrasyon SSS paketi** | [`docs/tr/faq/faq-gdp-platform.md`](./docs/tr/faq/faq-gdp-platform.md) |
| **Kimlik, Felsefe ve Ekip** | 3 / 3 | Me the Tech Hakkında, "Ben" Sizsiniz manifestosu, çekirdek ekip ve ekip SSS | [`docs/tr/overview/about-me-the-tech.md`](./docs/tr/overview/about-me-the-tech.md) |
| **Blog, Kaynak, Vitrin ve Yasal** | 12 / 12 | Mühendislik yazıları, SRM Engine, Kaktüs Doktoru ve Minimalisfy vaka çalışmaları, Gizlilik/Koşullar/İade/Çerez | [`docs/tr/INDEX.md`](./docs/tr/INDEX.md) |
| **Me the Tech Feed (v1.0.0)** | **142 MIT** *(MCP’de canlı)* | [`methetech/feed`](https://github.com/methetech/feed) ve [feed.methe.tech](https://feed.methe.tech/) üzerinde kanonik; `https://mcp.methe.tech` içinde `collection: "feed"` altında canlı sorgulanır | [`docs/tr/products/product-feed.md`](./docs/tr/products/product-feed.md) |

---

## Canlı Yüzeyler ve Bağlantılar

- **Ana Web Sitesi:** [methe.tech/tr](https://methe.tech/tr) (TR) · [methe.tech](https://methe.tech/) (EN)
- **Yardım Merkezi:** [methe.tech/yardim/](https://methe.tech/yardim/) (TR) · [methe.tech/help/](https://methe.tech/help/) (EN)
- **GDP Teknik Platformu:** [mcp.methe.tech/tr/gdp](https://mcp.methe.tech/tr/gdp) · [İndir](https://mcp.methe.tech/gdp/indir) · [Fiyatlandırma](https://mcp.methe.tech/gdp/fiyatlandirma) · [Sürüm Notları](https://mcp.methe.tech/gdp/surum-notlari) · [AI Ekosistemi](https://mcp.methe.tech/gdp/ile)
- **GDP Web Çalışma Alanı:** [gdp.methe.tech](https://gdp.methe.tech/)
- **Me the Tech Feed:** [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- **Korpus Parmak İzi:** [`MANIFEST.json`](./MANIFEST.json) (`cc99c226575ffeeb...`) · **İletişim:** [methe.tech/iletisim](https://methe.tech/iletisim/) · [@me_the_tech](https://x.com/me_the_tech)
