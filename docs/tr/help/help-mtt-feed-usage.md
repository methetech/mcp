# Me the Tech Feed: MIT lisanslı ajan becerileri ve artifact’leri kullanın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/feed-artifactlarini-kesfetme-ve-kullanma/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/discover-and-adopt-feed-artifacts/](../../en/help/help-mtt-feed-usage.md)  
> **MCP `doc_id`:** `help-mtt-feed-usage` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Me the Tech Feed kamusal MIT lisanslı artifact kataloğudur; ajan becerisini projenizde kullanmadan önce kaynağı, lisansı, uyumluluğu ve kanıtı inceleyin.

---

## Yayımlanmış artifact’leri keşfedin

[Feed](https://feed.methe.tech/) Me the Tech'in kamusal MIT lisanslı taşınabilir ajan artifact kataloğudur. İncelenmiş yayına [catalog.json](https://feed.methe.tech/catalog.json) üzerinden erişin; [envanter](https://feed.methe.tech/inventory.json) kaynak aşamasındaki kayıtlarla yayına uygun artifact’leri ayırır. [llms.txt](https://feed.methe.tech/llms.txt), [llms-full.txt](https://feed.methe.tech/llms-full.txt), `/.well-known/search?q={query}`, `/.well-known/ai-catalog.json`, `Accept: text/markdown` içerik müzakeresi ve [Atom](https://feed.methe.tech/atom.xml) Seviye 5 Ajan-Doğal makine keşfini destekler. Sabitlenmiş v1.0.0 kaynak kataloğunda 146 yayımlanmış artifact (`git-diff-patcher`, `agent-ready-web-surface` ve `preview-bound-cloud-mutations` dahil 73 temel ve 73 eşleşen uyumluluk testi) bulunur; sayının değişmez olduğunu varsaymak yerine güncel kataloğu okuyun.

## Kaynağı ve kanıtı inceleyin

Doğal biçimdeki artifact ve beraberindeki rehberi, lisansı, güvenlik beyanını, kökeni, uyumluluk ve doğrulama kaydını okuyun. L1 biçim ve L2 sözleşme/uyumluluk kontrolleri canlı model faydasını (L3–L5) kanıtlamaz. Uyumluluk kaydı adı geçen çalışma zamanı, sürüm ve sınırlara özeldir; kayıt bulunmaması evrensel destek anlamına gelmez. Web sitesi incelenmiş Feed kaynağının özet değeri doğrulanmış kopyasıdır, ikinci düzenlenebilir kayıt defteri değildir.

## MIT lisanslı ajan becerilerini projede kullanın

Feed artifact’lerini kendi projenizde MIT lisansı altında kullanabilir, gerekli telif ve lisans bildirimlerini koruyabilirsiniz; lisans çalışma zamanı yetkisi vermez.

Agent Skill için SKILL.md, lisans ve diğer dosyaları içeren tam doğal dizini koruyun, barındıran istemcinin belgelenmiş kurulum yolunu kullanın. İstem, politika, ajan ve paketlerin doğal biçimleri farklıdır; tümünü yürütülebilir eklenti saymayın. Beyan edilen ağ/dosya sistemi/yürütme etkilerini inceleyin, yalnızca gerekli çalışma zamanı izinlerini verin ve yeniden dağıtırken MIT bildirimlerini koruyun. Feed ve kimliksiz Docs MCP bilgi sağlar; hesap bağlantısı, model erişimi veya yürütme yetkisi vermez. Kamusal MCP'de collection feed ile search_docs ve read_docs kullanarak incelenmiş içeriği okuyun.

> **Yüzey:** `website` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
