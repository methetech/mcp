# Me the Tech — Açık Bilgi Tabanı ve Halka Açık MCP Dokümantasyonu

> **Türkçe** · [English version → `README.md`](./README.md)

Bu depo, **[methe.tech](https://methe.tech/tr)** web sitesinin ve halka açık **[Me the Tech Public Docs MCP Sunucusu](https://mcp.methe.tech/tr)**’nun (`https://mcp.methe.tech`) arkasındaki açık, sürümlenmiş bilgi tabanıdır. Buradaki her kılavuz, ürün dokümanı, mimari not, felsefe metni, hizmet kapsamı ve SSS maddesi, canlı siteyi ve halka açık MCP sunucusunu besleyen aynı incelenmiş iki dilli kaynaktan derlenir.

---

## Biz Kimiz?

**Me the Tech**; **Mete** ve **Eflatun Doğa** tarafından kurulan, çekirdek ekibinde **Onur** ve **Hamit**’in yer aldığı bağımsız bir yazılım mimarisi, yapay zekâ sistem mühendisliği ve ürün ekosistemidir.

Sıradan bir ajans değiliz. **Yerel öncelikli yapay zekâ geliştirici araçları, otonom yazılım sistemleri ve doğrulanabilir çalıştırma altyapıları** geliştiriyoruz — model zekâsını keşif, niyet ve yürütme yetkisini güvensiz bir kara kutuda eritmeden kontrollü ve gözlemlenebilir gerçek işe dönüştürüyoruz.

### Felsefemiz — *"Me", aslında sensin*

Me the Tech’teki **"Me" (Ben)** ifadesi aslında seni temsil eder. Kod, mimari, tasarım ve teknoloji insanları kontrol panellerine hapsetmek için değil; vizyonuna hizmet etmek, angaryayı azaltmak ve yaratıcı alanı büyütmek için vardır.

- **Yerel öncelikli yetki sınırı:** Kod deposu yazımları, yalıtımlı terminal komutları, yerel uygulama eylemleri ve Git yayınları her zaman kendi bilgisayarındaki açık yerel politikayla yönetilir.
- **İddia değil kanıt:** Kuyruğa alınan öneri, diske uygulanan yama, geçen yalıtımlı kontrol ve onaylanan Git push dört ayrı doğrulanabilir makbuz olarak izlenir.
- **%0 yapay zekâ model komisyonu:** Kendi yapay zekâ istemcilerini (ChatGPT, Claude, Codex, Gemini, Antigravity) veya yerel modellerini araya token komisyonu girmeden kullanırsın.
- **Doğal iki dilli mimari:** İngilizce ve Türkçe dokümanlar `?lang=tr` yaması olmadan birebir gerçek çevrilmiş kanonik URL’lere sahiptir.

Felsefenin tamamını oku: [`docs/tr/overview/philosophy.md`](./docs/tr/overview/philosophy.md) · [Canlı sayfa](https://methe.tech/hakkimda/felsefem/)

---

## İki Ayrı Me the Tech MCP Sunucusu (Önemli Ayrım)

Me the Tech, net bir güvenlik sınırı için **iki ayrı MCP sunucusu** işletir:

| MCP Sunucusu | Uç Nokta (URL) | Kimlik Doğrulama | Amaç |
| --- | --- | --- | --- |
| **Me the Tech Public Docs MCP** *(bu depo)* | `https://mcp.methe.tech` | **Yok** (sıfır giriş, salt okunur) | Resmi Me the Tech dokümantasyonunu, Yardım Merkezi kılavuzlarını, felsefeyi, ürünleri, hizmetleri, SSS’yi ve kanonik EN/TR linkleri herhangi bir yapay zekâ istemcisinden doğrudan sorgulamak. |
| **Git Diff Patcher (GDP) Çalıştırma MCP’si** | `https://mcp.methe.tech/gdp/mcp` | **OAuth 2.1 / Hesap + Yerel GDP Node** | Yapay zekâ istemcilerini kendi bilgisayarındaki yetkili kod depolarına, Patch Doctor’a, çekirdek yalıtımlı terminale, eklentisiz yerel uygulamalara (Blender), yerel modellere ve onaylı Cloudflare/GCP bağlantılarına bağlamak. |

### Herhangi Bir Yapay Zekâ İstemcisini Halka Açık Dokümantasyon MCP’sine Bağlama (`https://mcp.methe.tech`)

Hesap, API anahtarı veya yerel kurulum gerekmez. `https://mcp.methe.tech` adresini uzak Streamable HTTP MCP sunucusu olarak eklemen yeterli:

```json
{
  "mcpServers": {
    "methetech-docs": {
      "url": "https://mcp.methe.tech"
    }
  }
}
```

**Sunulan Salt Okunur Araçlar (3 GDP standardı araç):**
1. `inspect_methetech` — Kimlik, felsefe, ürünler (Feed v1.0.0 dahil), çift MCP mimarisi, hizmetler, ekip, kanonik iki dilli site haritası ve `topic: "catalog"` ile tüm dokümantasyon koleksiyonları ile yayınlanmış 142 Feed artefaktını listeleme.
2. `search_docs` — Dokümantasyon ve Feed artefaktları arasında hızlı Türkçe/İngilizce çoklu sorgu araması (tek çağrıda `query` + 4 adede kadar `additional_queries`) ve tek turda arama + okuma için isteğe bağlı `include_top_docs` (0–3).
3. `read_docs` — Tek çağrıda 1 ila 6 dokümanı, belirli `#section_id` bölümlerini veya Feed v1.0.0 artefaktlarını sınırlı karakter bütçesi altında kısmi hata toleransı ve kanonik canlı linklerle toplu okur.

---

## Ürünlerimiz ve Nasıl Kullanılır?

| Ürün | Durum | Canlı Sayfa | Dokümantasyon |
| --- | --- | --- | --- |
| **Git Diff Patcher (GDP)** | Canlı · Windows, macOS, Linux ve GDP Web | [mcp.methe.tech/tr/gdp](https://mcp.methe.tech/tr/gdp) | [Ürün Rehberi](./docs/tr/products/product-git-diff-patcher.md) · [Yardım Merkezi (64 rehber)](./docs/tr/INDEX.md#yardim-merkezi) |
| **Me the Tech Feed** | Canlı · v1.0.0 · 142 MIT Ajan Artefaktı | [feed.methe.tech](https://feed.methe.tech/) | [Ürün Rehberi](./docs/tr/products/product-feed.md) · [Kanonik Depo (`methetech/feed`)](https://github.com/methetech/feed) |
| **Ekobol** | Ar-Ge · Çoklu Pazaryeri Ticaret | [methe.tech/urunler/ekobol](https://methe.tech/urunler/ekobol/) | [Ürün Rehberi](./docs/tr/products/product-ekobol.md) |
| **Akademik Makale ve Medya Analiz Platformu** | Ar-Ge · Yerel Kanıt Çalışma İstasyonu | [methe.tech/urunler/akademik-makale-ve-medya-analiz-platformu](https://methe.tech/urunler/akademik-makale-ve-medya-analiz-platformu/) | [Ürün Rehberi](./docs/tr/products/product-academic-article-and-media-analysis-platform.md) |
| **SRM Engine** | Açık Kaynak · XML Görsel Blueprint | [methe.tech/kaynak/srm-engine](https://methe.tech/kaynak/srm-engine/) | [Kaynak Rehberi](./docs/tr/source/source-srm-engine.md) |

### Canlı Yüzeylerin Kullanımı
- **Ana Web Sitesi:** [methe.tech/tr](https://methe.tech/tr) (TR) · [methe.tech](https://methe.tech/) (EN)
- **Yardım Merkezi:** [methe.tech/yardim/](https://methe.tech/yardim/) (TR) · [methe.tech/help/](https://methe.tech/help/) (EN)
- **Me the Tech Feed Kataloğu:** [feed.methe.tech](https://feed.methe.tech/) · [github.com/methetech/feed](https://github.com/methetech/feed) — 142 MIT artefaktı `https://mcp.methe.tech` içinde `collection: "feed"` altında canlı indekslenmiştir (yerel artefakt dosyaları burada kopyalanmadan `methetech/feed` deposunda kanonik kalır)
- **GDP Web Çalışma Alanı:** [gdp.methe.tech](https://gdp.methe.tech/) — Windows, macOS ve Linux düğümleri için tarayıcıdan görsel farklar, terminal kokpiti, onaylar ve ayarlar
- **GDP İndirme:** [mcp.methe.tech/gdp/indir](https://mcp.methe.tech/gdp/indir) (Windows Microsoft Store / `winget`, macOS Apple Silicon `.dmg` / `install.sh`, Linux `.deb` / `install.sh`)
- **GDP Fiyatlandırma:** [mcp.methe.tech/gdp/fiyatlandirma](https://mcp.methe.tech/gdp/fiyatlandirma) (Ücretsiz $0 · Lite $2/ay · Plus $5/ay · Pro $10/ay — %0 model komisyonu)

---

## Depo Yapısı

- [`docs/tr/INDEX.md`](./docs/tr/INDEX.md) — Eksiksiz Türkçe bilgi tabanı (**118 doküman**: Yardım Merkezi, Feed özeti dahil Ürünler, Felsefe, Hizmetler, SSS, Blog, Açık Kaynak, Vaka Çalışmaları, Ekip, Yasal)
- [`docs/en/INDEX.md`](./docs/en/INDEX.md) — Complete English knowledge base (**118 documents**: Help Center, Products including Feed overview, Philosophy, Services, FAQ, Blog, Open Source, Cases, Team, Legal)
- **Feed Yerel Artefaktları (142 MIT):** Kanonik olarak [`github.com/methetech/feed`](https://github.com/methetech/feed) ve [`feed.methe.tech`](https://feed.methe.tech/) üzerinde barındırılır, `https://mcp.methe.tech` üzerinden canlı sorgulanır
- [`MANIFEST.json`](./MANIFEST.json) — `https://mcp.methe.tech` ile 1:1 eşleşen deterministik korpus parmak izi (`9d59b820c9f6ef46...`)

---

## İletişim ve Geri Bildirim

- İletişim: [methe.tech/iletisim](https://methe.tech/iletisim/)
- Geri Bildirim: [methe.tech/geri-bildirim](https://methe.tech/geri-bildirim/)
- X / Twitter: [@me_the_tech](https://x.com/me_the_tech)
