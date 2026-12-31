# Antigravity için Git Diff Patcher

> **Canlı Kanonik Sayfa:** https://methe.tech/kaynak/antigravity-icin-git-diff-patcher/  
> **İngilizce Sürüm:** [https://methe.tech/source/git-diff-patcher-for-antigravity/](../../en/source/source-git-diff-patcher-for-antigravity.md)  
> **MCP `doc_id`:** `source-git-diff-patcher-for-antigravity` · **Koleksiyon:** `source` · **Güncelleme:** 2026-12-30

GDP’nin Google Antigravity için ince, barındırılan odaklı eklentisi: Streamable HTTP OAuth MCP yapılandırması, yerel-doğal çalışma kuralı ve altı taşınabilir iş akışı becerisi.

---

## Neden İnce ve Barındırılan Odaklı Bir Eklenti Tasarladık?

Birçok IDE ve ajan eklentisi kendi ağırlığı altında ezilir: yanına ikinci bir arka plan servisi paketler, sunucunun bir sonraki sürümünde eskiyecek statik araç şemalarını kopyalar ya da yerel dosya ve terminal yetkisi için ana editörle çekişmeye girer. **Antigravity için Git Diff Patcher** (`gdp-agy`) tam tersi bir mimari sınır çizer.

Google Antigravity; sıradan yerel dosya düzenleme, kod tabanı arama ve terminal çalıştırma sahipliğini tamamen kendinde tutar. Eklenti ise [Git Diff Patcher (GDP)](https://mcp.methe.tech/gdp) kontrol düzlemine ince, MIT lisanslı bir köprü kurar: böylece çalışma bağlamı, ajanlar arası koordinasyon, bağlı cihazlar ve doğrulanabilir kanıtlar oturumlar boyunca kesintisiz taşınır — **gömülü gizli anahtar yok, statik araç kopyası yok, yerel daemon ikili dosyası yok**.

> **Keşfet. Koordine Et. Yürüt. Doğrula. Devam Et.**

## Paket Mimarisi

[`methetech/gdp-agy`](https://github.com/methetech/gdp-agy) deposunun tamamı, kurmadan önce beş dakikada satır satır denetlenebilecek kadar yalındır:

- **`plugin.json`** — Eklenti üst verilerini, marka simgesini, başlangıç istemlerini ve MIT lisans bilgisini tanımlayan Antigravity v1 manifestosu.
- **`mcp_config.json`** — Yerleşik OAuth 2.0 (PKCE) doğrulamasıyla doğrudan `https://mcp.methe.tech/gdp/mcp` Streamable HTTP ucuna bağlanan tek barındırılan MCP tanımı (`gdp`).
- **`rules/gdp-coworker.md`** — Yerel düzenlemeyi Antigravity’nin doğal araçlarında tutarken; süreklilik, Agora koordinasyonu, uzak düğümler, kanıt fişleri ve seçici Git yayımlamasını GDP’nin yetkili yüzeylerine yönlendiren her zaman aktif çalışma kuralı.
- **`skills/*/SKILL.md`** — Doğrudan [Feed](https://feed.methe.tech/) kataloğundan MIT lisansı altında dağıtılan, Antigravity ve ChatGPT entegrasyonlarında birebir paylaşılan altı taşınabilir iş akışı becerisi.

### Barındırılan MCP Bağlantısı (`mcp_config.json`)

Araç keşfi canlı kontrol düzleminden dinamik olarak yapıldığı için Antigravity oturumunuz her zaman hesabınız, seçili düğümünüz ve yerel cihaz politikanızın izin verdiği güncel araçları görür — bayatlamış şema kopyalarıyla uğraşmazsınız.

```json
{
  "mcpServers": {
    "gdp": {
      "url": "https://mcp.methe.tech/gdp/mcp",
      "timeoutSeconds": 120
    }
  }
}
```

### Eklenti Manifestosu (`plugin.json`)

```json
{
  "$schema": "https://antigravity.google/schemas/v1/plugin.json",
  "name": "git-diff-patcher",
  "displayName": "Git Diff Patcher",
  "version": "1.0.0",
  "homepage": "https://mcp.methe.tech/gdp",
  "repository": "https://github.com/methetech/gdp-agy",
  "license": "MIT"
}
```

## Altı Temel İş Akışı Becerisi

Eklenti, [Feed](https://feed.methe.tech/) kaynağından gelen altı odaklı Ajan Becerisi (Agent Skills) içerir. Her beceri, genel geçer şablon cümleler yerine çok oturumlu yazılım mühendisliğinde gerçek bir arıza modunu önlemeye odaklanır:

| Beceri | Operasyonel Odak |
| --- | --- |
| **`git-diff-patcher`** | Bağlı GDP düğümünü ve çalışma alanını dinamik olarak bağla, canlı Git durumunu incele, denetlenebilir yamalar hazırla ve sonuçları doğrula. |
| **`evidence-first-repo-work`** | Düzenleme öncesi gerçek çalışma ağacını oku, kullanıcının commit’lenmemiş işlerini koru, kuyruğa alınan işi doğrulanmış etki kanıtından ayır. |
| **`operate-agent-capabilities`** | Dinamik araç kataloğunu (`search_tools`, `inspect_tool`) keşfet, en dar güvenli yürütme biçimini seç ve belirsiz işlemleri tekrar yazmadan uzlaştır. |
| **`review-code-changes`** | Yamaları, diff’leri ve pull request’leri somut hatalar, regresyonlar, güven sınırı kusurları ve eksik doğrulamalar açısından denetle. |
| **`resume-interrupted-work`** | Sohbet sıfırlaması, bağlam sıkıştırması veya devir sonrasında canlı kanonik durumu, etkin kısıtları ve başarısız denemeleri eksiksiz geri yükle. |
| **`coordinate-independent-work`** | Gerçekten bağımsız paralel işleri böl, Agora dosya sahiplenmeleriyle yazma çakışmasını önle, incelemeleri bağımsız tut ve birleşmiş sonucu doğrula. |

## Üç Kademeli Bağlantı Modu

Kullanılabilir yetenekler yalnızca açıkça giriş yaptığınız ve yetkilendirdiğiniz kapsamla genişler; arka planda sessiz yetki yükseltme olmaz:

| Mod | Gereksinim | Kullanılabilir Yetenekler |
| --- | --- | --- |
| **Demo Çalışma Alanı** | Tarayıcı OAuth girişi (yerel kurulum gerekmez) | Örnek okuma/inceleme odaklı demo depo (`list_repos`, sınırlı okumalar, Patch Doctor ön kontrolü, inceleme kuyruğu). |
| **Barındırılan Hesap Modu** | MetheTech GDP hesabı (masaüstü çevrimdışı olsa bile) | Dinamik katalog keşfi, Agora ekip tartışmaları ve zaman çizelgesi, kalıcı görev sürekliliği/checkpoint’leri ve düğüm envanteri. |
| **Bağlı Cihaz / Düğüm Modu** | Yetkili ve çevrimiçi **GDP Desktop** veya **GDP Node** | Çok düğümlü tam depo incelemesi, onay aracılı yamalar (`submit_patch`, `doctor_patch`), hedefli yerel testler, seçici Git yayımlama istekleri (`request_git_publication`), nitelikli harici ajan oturumları ve yetkili bulut akışları. |

## Kurulum ve Hızlı Başlangıç

Eklentiyi Antigravity CLI, App veya IDE içinden doğrudan GitHub üzerinden kurabilirsiniz:

```bash
agy plugin install https://github.com/methetech/gdp-agy
```

İstendiğinde (veya `/plugin` / `/mcp` → **Sign in** üzerinden) tarayıcıda OAuth 2.0 (PKCE) doğrulamasını tamamlayın. Ardından köprüyü şu somut istemlerden biriyle deneyebilirsiniz:

- *"Devam eden GDP işlerimi bul, en son bağlam ve kanıtları getir ve neyin dikkat gerektirdiğini özetle."*
- *"Ortak dosyalara dokunmadan önce bu depo için Agora tartışmalarını ve aktif dosya sahiplenmelerini kontrol et."*
- *"Hangi bağlı düğümler ve harici ajanlar çevrimiçi göster, bu görev için sınırlı bir doğrulama planı çıkar."*

Adım adım kurulum ekranları, OAuth sorun giderme ve yerel politika ayarları için [Antigravity’yi GDP’ye Bağlama Rehberi](https://methe.tech/yardim/gdp/antigravity-gdp-baglantisi/) sayfasına bakabilirsiniz.

## İnsan Otoritesi, Sınırlar ve Lisans Ayrımı

- **İnsan yönetiminde otonomi:** GDP’ye giriş yapmak otomatik olarak dosya sistemi, terminal, bulut veya Git push yetkisi vermez. Antigravity’nin yerel izin onayları ve GDP Desktop’ın cihaz politikası her adımda bağlayıcıdır.
- **Fail-closed hedef bağlama:** Uzak ve aracılı işlemler başka bir klasöre veya cihaza sessizce düşmek yerine açıkça doğrulanmış `node_id` ve `workspace_id` kimliği gerektirir.
- **Açık kaynak ve barındırılan hizmet sınırı:** `gdp-agy` eklenti paketi ve paket içindeki altı beceri [GitHub](https://github.com/methetech/gdp-agy) üzerinde **MIT Lisansı** ile yayımlanır (becerilerin ana kataloğu [Feed](https://feed.methe.tech/) üzerindedir). [mcp.methe.tech/gdp](https://mcp.methe.tech/gdp) adresindeki barındırılan Git Diff Patcher hizmeti ayrı ve tescilli bir hizmettir; GitHub dağıtımı Google onayı anlamına gelmez.
