# Me the Tech — Açık Bilgi Tabanı ve Halka Açık MCP Dokümantasyonu

> **Türkçe** · [English version → `README.md`](./README.md) · [`llms.txt`](./llms.txt) · [MIT Lisansı](./LICENSE)

Bu depo **[methe.tech](https://methe.tech/tr)** ve kimlik doğrulamasız **[Me the Tech Public Docs MCP Sunucusu](https://mcp.methe.tech)** ile ilişkili sürümlenmiş iki dilli kamusal bilgi tabanıdır. Yardım Merkezi, GDP araç sözleşmeleri, yapay zekâ entegrasyonları, fiyatlandırma, sürümler, hizmetler ve SSS'leri derler. Kapsam ve güncellik mevcut kamusal kaynak ve dağıtılan corpus ile karşılaştırılmalıdır.

---

## İki Ayrı Me the Tech MCP Sunucusu (Güvenlik Sınırı)

| MCP Sunucusu | Uç Nokta (URL) | Kimlik Doğrulama | Amaç |
| --- | --- | --- | --- |
| **Me the Tech Public Docs MCP** *(bu depo)* | `https://mcp.methe.tech` | **Yok** (sıfır giriş, salt okunur) | Bu depo anlık görüntüsü 231 TR + 231 EN belge ve 146 MIT Feed artefaktını indeksler; canlı eşleşmeyi dağıtım parmak iziyle doğrulayın. |
| **Git Diff Patcher (GDP) Çalıştırma MCP’si** | `https://mcp.methe.tech/gdp/mcp` | **OAuth 2.1 / Hesap + Yerel GDP Node** | Yapay zekâ istemcilerini kendi bilgisayarınızdaki yetkili kod depolarına, Patch Doctor’a, çekirdek yalıtımlı terminale, tipli yerel uygulama araçlarına (Blender, Unity, Unreal, Godot), Ollama çıkarımına ve yetkili web/ticaret/bulut entegrasyonlarına bağlamak; hedef hazırlığı ve politika geçerlidir. |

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

1. **`inspect_methetech`** — Kimlik, felsefe, ürünler (Feed v1.0.0 dahil), çift MCP mimarisi, hizmetler, ekip, kanonik EN/TR site haritası ve `topic: "catalog"` ile tüm koleksiyonlar + 146 Feed artefaktını listeleme.
2. **`search_docs`** — Hızlı TR/EN + Feed çoklu sorgu araması (tek çağrıda `query` + 4 adede kadar `additional_queries` = 5 sorgu) ve tek turda arama + okuma için `include_top_docs` (0–3).
3. **`read_docs`** — Tek çağrıda 1–6 dokümanı, belirli `section_id` bölümlerini veya Feed v1.0.0 MIT artefaktlarını sınırlı karakter bütçesi ve kısmi hata toleransıyla toplu okur.

Arama, model tarafından üretilmiş yanıt değil sıralanmış kaynak adayları döndürür. Soru dilini seçin, ilgili kanıtı okuyun, doküman adresini ve tarihini belirtin; kamusal kaynak yetersizse açıkça söyleyin. Bölüm kimliği bir MCP erişim işaretçisidir; üretilen web sayfası başlığına karşılık gelmeyebilir.

---

## Bu Depoda Neler Var? (231 TR + 231 EN + 146 İndekslenmiş Feed Artefaktı)

| Koleksiyon | Doküman (TR / EN) | Kapsam | Giriş Noktası |
| --- | ---: | --- | --- |
| **Yardım Merkezi** | 103 / 103 | Görev odaklı giriş dizini + Windows, macOS ve Linux platform notlu 102 rehber | [`docs/tr/help/help-getting-started-index.md`](./docs/tr/help/help-getting-started-index.md) |
| **GDP Teknik Referans** | 17 / 17 | **108 araçlık GDP Tool Atlas anlık görüntüsü**, iş akışı reçeteleri, 5 planlı fiyatlandırma matrisi, çapraz platform indirme, OAuth MCP sözleşmesi, belgelenmiş 13 sürüm kaydı | [`docs/tr/reference/gdp-tool-atlas-overview.md`](./docs/tr/reference/gdp-tool-atlas-overview.md) |
| **GDP ile AI Ekosistemi** | 37 / 37 | AI istemcileri, bulut/web ve ticaret hizmetleri, yerel modeller, oyun motorları ve 3B araçlar; gerçek kapsam canlı bağlantıya bağlıdır | [`docs/tr/integrations/gdp-with-ecosystem.md`](./docs/tr/integrations/gdp-with-ecosystem.md) |
| **Ürünler ve MCP Geçidi** | 6 / 6 | GDP, Feed v1.0.0, Ekobol, Akademik Analiz Platformu ve MCP Geçidi derin mimari + SSS’leri | [`docs/tr/products/products-catalog.md`](./docs/tr/products/products-catalog.md) |
| **Hizmetler ve Ticaret** | 36 / 36 | Genel Bakış + 5 Alan Merkezi + Ticaret Merkezi + hizmet sayfaları ve mevcut sayfa SSS’leri | [`docs/tr/services/services-overview.md`](./docs/tr/services/services-overview.md) |
| **Site Geneli SSS’ler** | 12 / 12 | 6 genel SSS kategorisi + **47 sayfa bazlı SSS paketi** + **37 ekosistem entegrasyon SSS paketi** | [`docs/tr/faq/faq-gdp-platform.md`](./docs/tr/faq/faq-gdp-platform.md) |
| **Kimlik, Felsefe ve Ekip** | 3 / 3 | Me the Tech Hakkında, "Ben" Sizsiniz manifestosu, çekirdek ekip ve ekip SSS | [`docs/tr/overview/about-me-the-tech.md`](./docs/tr/overview/about-me-the-tech.md) |
| **Blog, Kaynak, Vitrin ve Yasal** | 17 / 17 | Mühendislik yazıları, SRM Engine, Kaktüs Doktoru ve Minimalisfy vaka çalışmaları, Gizlilik/Koşullar/İade/Çerez | [`docs/tr/INDEX.md`](./docs/tr/INDEX.md) |
| **Me the Tech Feed (v1.0.0)** | **146 MIT** *(bu anlık görüntüde indekslenmiş)* | [`methetech/feed`](https://github.com/methetech/feed) ve [feed.methe.tech](https://feed.methe.tech/) üzerinde kanonik; burada `collection: "feed"` altında indekslenir; dağıtılan korpusu ayrıca doğrulayın | [`docs/tr/products/product-feed.md`](./docs/tr/products/product-feed.md) |

---

## Canlı Yüzeyler ve Bağlantılar

- **Ana Web Sitesi:** [methe.tech/tr](https://methe.tech/tr) (TR) · [methe.tech](https://methe.tech/) (EN)
- **Yardım Merkezi:** [methe.tech/yardim/](https://methe.tech/yardim/) (TR) · [methe.tech/help/](https://methe.tech/help/) (EN)
- **GDP Teknik Platformu:** [mcp.methe.tech/tr/gdp](https://mcp.methe.tech/tr/gdp) · [İndir](https://mcp.methe.tech/gdp/indir) · [Fiyatlandırma](https://mcp.methe.tech/gdp/fiyatlandirma) · [Sürüm Notları](https://mcp.methe.tech/gdp/surum-notlari) · [AI Ekosistemi](https://mcp.methe.tech/gdp/ile)
- **GDP Web Çalışma Alanı:** [gdp.methe.tech](https://gdp.methe.tech/)
- **Me the Tech Feed:** [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed)
- **Halka açık Antigravity eklentisi (MIT):** [github.com/methetech/gdp-agy](https://github.com/methetech/gdp-agy) · Kurulum: `agy plugin install https://github.com/methetech/gdp-agy`. Bağımsız entegrasyondur; Google onayı ima edilmez.
- **Korpus Parmak İzi:** [`MANIFEST.json`](./MANIFEST.json) (`2e1c525f6a15f490...`) · **İletişim:** [methe.tech/iletisim](https://methe.tech/iletisim/) · [@me_the_tech](https://x.com/me_the_tech)
