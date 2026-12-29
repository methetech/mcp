# Me the Tech Feed (v1.0.0)

> **Canlı Kanonik Sayfa:** https://feed.methe.tech/  
> **İngilizce Sürüm:** [https://feed.methe.tech/](../../en/products/product-feed.md)  
> **MCP `doc_id`:** `product-feed` · **Koleksiyon:** `products` · **Güncelleme:** 2026-12-30

146 taşınabilir MIT lisanslı yapay zekâ ajan Becerisi, İstemi, Kuralı, Ajanı, İş Akışı, Politikası, Profili, Bağlantısı, Paketi ve Uygunluk Değerlendirmesinden oluşan açık kaynak katalog.

---

**Açık Kaynak MIT Ajan Artefakt Kataloğu** (Canlı · v1.0.0 · 146 Yayınlanmış Artefakt)

Me the Tech Feed (`https://feed.methe.tech`); Beceriler (Skills), İstemler (Prompts), Kurallar (Rules), Ajanlar (Agents), İş Akışları (Workflows), Politikalar (Policies), Profiller (Profiles), Bağlantılar (Connections), Paketler (Packs) ve eşlik eden Uygunluk Değerlendirmelerini (Conformance Evals — 566 sentetik test vakası) kapsayan **146 taşınabilir MIT lisanslı yapay zekâ ajan artefaktının** açık kataloğudur.

## Feed Neler İçerir?

Feed v1.0.0 içindeki her artefakt MIT lisansı altında sıfırdan kaleme alınmıştır; açık güvenlik ve ifşa beyanı, eşlik eden README rehberi taşır ve L1/L2 yapısal ile sözleşme uygunluk kontrollerinden geçer. Canlı model kıyaslamaları (L3–L5) ve çalışma zamanı uyumluluğu statik doğrulamayla karıştırılmadan ayrı izlenir.

| Artefakt Ailesi | Adet | MCP Katalog Filtresi |
| --- | ---: | --- |
| `skill` | 17 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "skill" })` |
| `prompt` | 11 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "prompt" })` |
| `rule` | 19 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "rule" })` |
| `agent` | 5 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "agent" })` |
| `workflow` | 7 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "workflow" })` |
| `policy` | 6 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "policy" })` |
| `profile` | 2 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "profile" })` |
| `connection` | 1 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "connection" })` |
| `pack` | 5 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "pack" })` |
| `eval` | 73 | `inspect_methetech({ topic: "catalog", collection: "feed", category: "eval" })` |

## Feed Artefaktlarını Doğrudan Bu MCP Sunucusundan Sorgulama

Yayınlanmış tüm 146 Feed v1.0.0 artefaktı `https://mcp.methe.tech` altında `collection: "feed"` içinde doğrudan indekslenmiştir (Feed kaynak metinleri kanonik İngilizce MIT artefaktlarıdır):

- Aileye göre listeleme: `inspect_methetech({ topic: "catalog", collection: "feed", category: "skill" })`
- Tek çağrıda arama + okuma: `search_docs({ query: "evidence first repo", collection: "feed", include_top_docs: 2 })`
- Çoklu artefakt okuma: `read_docs({ items: [{ doc_id: "feed-evidence-first-repo-work" }, { doc_id: "feed-bounded-capability-design" }] })`

## Güvenli Kullanım ve Yayın Sınırları

Artefaktı kurmadan önce host uyumluluğunu ve güvenlik beyanlarını inceleyin; L1/L2 statik kontrollerdir, canlı model performansı kanıtı değildir. Yayın kataloğu, envanter ve doğrulama ayrımı için `help-mtt-feed-usage` rehberine bakın.

## Kanonik Bağlantılar

- Canlı Katalog: [feed.methe.tech](https://feed.methe.tech/)
- Kanonik Kaynak Deposu (MIT): [github.com/methetech/feed](https://github.com/methetech/feed)
- Makine tarafından okunabilir yayın kataloğu: [catalog.json](https://feed.methe.tech/catalog.json)
- Envanter (yayın garantisi değildir): [inventory.json](https://feed.methe.tech/inventory.json)
- Keşif: [llms.txt](https://feed.methe.tech/llms.txt) · [llms-full.txt](https://feed.methe.tech/llms-full.txt) · [Atom](https://feed.methe.tech/atom.xml)
