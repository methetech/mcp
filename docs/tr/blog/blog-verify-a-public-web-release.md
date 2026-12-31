# Bir Web Yayını Nasıl Doğrulanır?

> **Canlı Kanonik Sayfa:** https://methe.tech/blogum/web-yayinini-dogrulama/  
> **İngilizce Sürüm:** [https://methe.tech/blog/verify-a-public-web-release/](../../en/blog/blog-verify-a-public-web-release.md)  
> **MCP `doc_id`:** `blog-verify-a-public-web-release` · **Koleksiyon:** `blog` · **Güncelleme:** 2026-12-30

Dağıtım kökeni, uç önbellek başlıkları, sürüm kayması koruması, çift dilli SEO denetimi ve anlık geri dönüş kanıtlarını kapsayan 5 katmanlı canlı doğrulama protokolü.

---

## "CI Yeşil + Deploy Bitti" Neden Hâlâ Canlıyı Patlatır?

Her yazılım ekibi aynı pahalı dersi er ya da geç öğrenir: yeşil bir Git commit’i, geçen yerel testler ve barındırma platformundan dönen `200 OK` bildirimi, **ziyaretçinin yeni sürümü gördüğünü kanıtlamaz**. Yerel derlemenizle uç CDN arkasındaki gerçek tarayıcı arasında CI’ın hiç görmediği dört sessiz arıza sınıfı vardır:

- **Alan adı yayılım kayması:** Önizleme adresiniz (`*.pages.dev`, `*.vercel.app`) yeni derlemeyi anında sunarken, ana özel alan adınız bir süre daha eski Worker’ı veya bayat HTML önbelleğini döndürebilir.
- **Sürüm kayması (Deployment Skew):** Yayından beş dakika önce sayfayı açan ziyaretçi bir bileşene tıklayıp eski hash’li parçayı (`app.8a2f1c.js`) istediğinde, silinmiş dosya yüzünden JavaScript yerine `Content-Type: text/html` dönen bir `404` sayfası alır.
- **Önbellek anahtarı ve başlık bozulması:** Yanlış bir CDN kuralı kişiselleştirilmiş `/api/*` yanıtını önbelleğe alır, içerik pazarlığı yapan uçta `Vary: Accept, Accept-Encoding` başlığını düşürür ya da silinmiş varlıklara bakan eski HTML’i servis eder.
- **Sessiz SEO ve yönlendirme regresyonları:** Kırık bir kanonik URL, kopmuş `hreflang` eşleşmesi, yanlışlıkla kalmış `noindex` veya eksik sitemap girdisi tüm birim testlerinden geçer ama haftalarca organik trafiği eritir.

Doğrulama bir his ya da panel rozeti değildir; gerçek ziyaretçilerin vurduğu alan adları, başlıklar ve tarayıcı durumları üzerinden yapılan **bağımsız canlı geri okumadır** — tıpkı [2026'da Yapay Zeka Kalite Kontrolü İçin 5 Madde](https://methe.tech/blogum/2026da-yapay-zeka-kalite-kontrolu-icin-5-madde/) yazısında anlattığımız kanıt disiplininde olduğu gibi.

## 5 Katmanlı Canlı Web Yayını Doğrulama Protokolü

Yerel doğrulama ile canlı yayın doğrulamasını iki ayrı aşama olarak ele alın. Beş canlı katmanın tamamı özel alan adında aynı sürümde uzlaşana kadar yayın durumu **beklemede** kalır.

| Katman | CI Yerelde Neyi Kontrol Eder? | Canlı Geri Okuma Neyi Kanıtlar? | Arıza Sinyali |
| --- | --- | --- | --- |
| **1. Köken Eşleştirmesi** | Git SHA ve temiz derleme çıkışı | Canlı özel alan adı beklenen revizyon / dağıtım kimliği ve görünür DOM değişikliğini sunar | Özel alan adı önizleme URL’sinin gerisinde kalır |
| **2. Uç Önbellek ve Başlıklar** | Statik `_headers` sözdizimi | Canlı `Cache-Control`, `CDN-Cache-Control`, `Vary`, `Content-Type`, CSP ve özel uçlarda `no-store` | Önbelleklenmiş oturum yanıtı, eksik `Vary` veya JS yerine HTML dönmesi |
| **3. Sürüm Kayması ve SW** | Tek derlemelik temiz varlık paketi | Yayından önce açılmış sekmeler eski hash’li parçaları hâlâ çeker; aktif Service Worker temiz güncellenir | `ChunkLoadError`, boş hidrasyon kabuğu veya takılı SW önbelleği |
| **4. SEO ve Yönlendirme Yüzeyi** | Şablon birim testleri | Kendine bakan kanonik, karşılıklı `hreflang`, `sitemap.xml`, `301` hedefleri ve geçersiz slug `404` | `200` dönen sahte 404, kopuk dil eşi veya yönlendirmede kaybolan sorgu |
| **5. Sentetik ve Geri Dönüş** | İzole sahte entegrasyon testleri | Salt okunur canlı yoklama geçer + değişmez geri dönüş hedefi ve expand/contract DB şeması hazırdır | Kanıt alınmadan ezilen hata veya geri dönüşü kilitleyen yıkıcı migrasyon |

## Katman 1: Kaynak Revizyonu, Dağıtım Kimliği ve Canlı Alan Adını Eşleştirin

Her yayın kaydında üç değişmez bilgiyi yan yana tutun:

1. **Onaylı Git commit SHA’sı** (ör. `15f3ab1`) — production derlemesinin tam kaynak ağacı.
2. **Platform dağıtım kimliği (Deployment ID)** — Cloudflare Pages, Workers veya konteyner kayıt sisteminin ürettiği benzersiz kimlik.
3. **Canlı geri okuma gözlemi** — yalnızca iç önizleme adresinden değil, etkilenen *her* özel alan adından (`https://example.com`, `https://docs.example.com`, `https://feed.example.com`) doğrudan çekilmiş yanıt.

Canlı yanıtta tartışmasız bir iz arayın: bir revizyon meta etiketi (`<meta name="presentation-revision" content="...">`), sürüm başlığı ya da yeni içerik yayımlıyorsanız tam `<h1>` başlığı ve giriş paragrafı. Dağıtım paneli *Aktif* dese bile özel alan adı hâlâ eski belgeyi döndürüyorsa, gözlemler eşitlenene kadar yayını tamamlanmış ilan etmeyin.

Daha önceki bir değişikliği bilerek yayına almadıysanız sonraki push’un ne taşıyacağını kontrol edin. Git tetikli derlemeler tüm dal ağacını birlikte derler; yarım kalan iş production dalında bırakıldıysa sonraki sıradan bir push o yarım işi de sessizce canlıya çıkarabilir.

## Katman 2: Toplu Önbellek Temizliğine Girmeden Uç Başlıklarını Denetleyin

Yayın sonrası kesintilerin büyük bölümü kılık değiştirmiş önbellek hatalarıdır. CDN’den dönen gerçek HTTP başlıklarını üç ayrı varlık sınıfında doğrulayın:

- **İçerik hash’li statik varlıklar (`/_astro/*.js`, `/*.css`, hash’li görseller):** Uzun ömürlü değişmezlik ve doğru MIME türüyle dönmelidir:
  ```http
  Cache-Control: public, max-age=31536000, immutable
  X-Content-Type-Options: nosniff
  ```
- **Herkese açık HTML belgeleri:** Tarayıcı doğrulamasını sıkı tutarken (`max-age=0`) uç önbelleğe kontrollü süre (`s-maxage=300, stale-while-revalidate=3600`) verin; böylece yayınlar dakikalar içinde yayılırken köken sunucu ezilmez. Aynı URL içerik pazarlığıyla hem HTML hem `text/markdown` sunuyorsa ([Ajanlara Hazır Web Yüzeyleri rehberimizdeki](https://methe.tech/yardim/gdp/ajan-hazir-web-yuzeylerini-denetleme/) gibi), CDN’in tarayıcıya Markdown veya ajana HTML karıştırmaması için `Vary: Accept, Accept-Encoding` başlığını doğrulayın.
- **Oturum, kimlik doğrulama ve kullanıcı durumu API’leri (`/api/auth/*`, `/api/user/*`, etkileşim uçları):** Açıkça `Cache-Control: no-store` ve `CDN-Cache-Control: no-store` döndürmelidir. Bir yolun `/api/` ile başlaması CDN’in onu önbelleğe almayacağını garanti etmez.

**Her yayından sonra "Tüm Önbelleği Temizle (Purge Everything)" düğmesine basmayın.** Gerçek trafik altında tüm küresel uç önbelleği sıfırlamak her POP noktasının aynı anda köken sunucunuza yüklenmesine (cache stampede) yol açar. Hash’li dosya adları ve kısa `s-maxage` HTML süreleri global purge olmadan temiz geçiş sağlar.

## Katman 3: Yayın Sınırını Geçen Ziyaretçileri Koruyun (Sürüm Kayması ve Service Worker)

Yeni derleme kusursuz olsa bile, HTML değiştiği milisaniyede önceki neslin hash’li JS/CSS dosyalarını silerseniz aktif kullanıcılar patlar. 2026’da canlı yayın doğrulaması **iki sınır geçişini** mutlaka test etmelidir:

1. **Açık sekme sürüm kayması kontrolü:** Yayından önce eski sayfayı bir sekmede açık bırakın. Yeni sürüm canlıya çıktıktan sonra o eski sekmede sonradan yüklenen (lazy-loaded) bir paneli veya modülü tetikleyin. Önceki neslin hash’li dosyası hâlâ `HTTP 200` ve doğru `application/javascript` / `text/css` türüyle dönmelidir — ya uçta çok nesilli varlık saklama ya da dağıtım kimliğine yapışkan yönlendirme ile.
2. **Kurulu Service Worker kontrolü:** Yeni yayını, sitenin Service Worker’ı halihazırda kurulu bir tarayıcı profilinde açın. Worker’ın silinmiş dosyalara bakan bayat HTML kabuğuna kilitlenmediğini, güncel belgeyi çektiğini ve yenilemede yeni varlık nesline pürüzsüz geçtiğini doğrulayın.

## Katman 4: Çift Dilli SEO, Kanonik Eşler, Yönlendirmeler ve 404 Negatif Kontrolü

Arama motoru regresyonları nadiren 500 fırlatır; çoğu zaman bozuk üst veriyle sessizce `200 OK` döner. Her içerik, yönlendirme veya şablon yayını sonrası canlı URL’de şu beş sinyali doğrulayın:

- **Kendine bakan kanonik:** İndekslenecek her sayfa `<link rel="canonical">` etiketinde kendi kesin canlı adresini (protokol, alan adı ve sondaki `/` kuralı birebir) belirtmelidir.
- **Karşılıklı `hreflang` eşleri:** Çift dilli yapılarda (ör. EN `/blog/...` ve TR `/blogum/...`) *her iki* adresi açın; birbirlerini doğru dil kodu ve `x-default` ile işaret ettiklerini doğrulayın.
- **Sitemap tutarlılığı:** `sitemap.xml` dosyasının `200` döndüğünü, yeni kanonik URL’leri içerdiğini ve emekli veya `noindex` sayfaları dışarıda bıraktığını kontrol edin.
- **Negatif 404 kontrolü:** Aynı yol ailesinde kesinlikle var olmayan bir slug isteyin (ör. `/blogum/__olmayan-yayin-testi__/`). Gerçek `HTTP 404` dönmelidir — `200 OK` dönen SPA kabuğu (soft-404) değil.
- **Tarihsel yönlendirme korunumu:** En az bir eski `301` bağlantısını takip edin; hem hedef alan adı/yolun doğruluğunu hem de korunması gereken sorgu parametrelerinin kaybolmadığını görün.

Yayın sonrası Google dizini, GA4, Tag Manager ve PageSpeed verilerini canlı URL bazında tek oturumda nasıl çapraz denetlediğimizi görmek için [MCP ile Google Search Console, GA4, GTM ve Merchant Center Rehberi](https://methe.tech/blogum/google-search-console-ga4-gtm-mcp-rehberi/) yazısına geçebilirsiniz.

## Kopyalamaya Hazır Canlı Geri Okuma Betiği

Deterministik yayın sonrası doğrulama için ağır SaaS araçlarına mahkûm değilsiniz. 35 satırlık bağımlılıksız bir Node betiği gerçek yayın hatalarının %90’ını beş saniyeden kısa sürede yakalar:

```javascript
// verify-live-release.mjs — özel alan adı geçişinden hemen sonra çalıştırın
const checks = [
  { url: 'https://methe.tech/blog/verify-a-public-web-release/', expectStatus: 200, mustInclude: ['rel="canonical"', 'hreflang="tr"'] },
  { url: 'https://methe.tech/blogum/web-yayinini-dogrulama/', expectStatus: 200, mustInclude: ['rel="canonical"', 'hreflang="en"'] },
  { url: 'https://methe.tech/blogum/__yayin-testi-404__/', expectStatus: 404, mustInclude: [] },
  { url: 'https://methe.tech/api/engagement/stats?type=blog&slug=verify-a-public-web-release', expectStatus: 200, expectHeader: ['cache-control', /no-store/i] },
];

for (const c of checks) {
  const res = await fetch(c.url, { redirect: 'manual', headers: { 'User-Agent': 'ReleaseVerifier/1.0' } });
  const body = await res.text();
  if (res.status !== c.expectStatus) throw new Error(`${c.url}: beklenen ${c.expectStatus}, gelen ${res.status}`);
  for (const needle of c.mustInclude ?? []) {
    if (!body.includes(needle)) throw new Error(`${c.url}: eksik "${needle}"`);
  }
  if (c.expectHeader) {
    const val = res.headers.get(c.expectHeader[0]) || '';
    if (!c.expectHeader[1].test(val)) throw new Error(`${c.url}: başlık ${c.expectHeader[0]}="${val}" sözleşmeye uymuyor`);
  }
  console.log(`PASS ${res.status} ${c.url}`);
}
```

Kimlik doğrulama, ödeme veya veritabanı yazması yapan hassas akışlarda canlı doğrulamayı kesinlikle **salt okunur** tutun. Veri yazan senaryoları sentetik hesaplar ve test modlu sağlayıcılarla izole önizleme ortamında çalıştırın.

## Katman 5: Her Kontrolü Anlık Geri Dönüşte Kullanılabilir Kılın

Doğrulamanın asıl değeri, bir sorun çıktığında stres altında körlemesine hata aramak yerine saniyeler içinde temiz geri dönüş yapabilmenizdir:

- **Müdahale etmeden önce kanıtı kaydedin:** Bir canlı kontrol başarısız olduğunda, düzeltme push’lamadan veya rollback yapmadan önce hatalı URL’yi, HTTP kodunu, yanıt başlıklarını, dağıtım kimliğini ve sorunlu alan adını saklayın.
- **Yeniden derlemeye değil değişmez işaretçi geri dönüşüne yaslanın:** Eski bir commit’i 5 dakika boyunca yeniden derlemek yerine, önceki değişmez dağıtımı işaretçi anahtarıyla saniyeler içinde geri etkinleştirebilen altyapı kullanın.
- **Veritabanını expand-and-contract ile koruyun:** Eski kodun hâlâ okuduğu bir kolonu aynı yayında silmeyin veya yeniden adlandırmayın. Önce nullable yeni kolonu ekleyin, geçiş yayını doğrulanıp oturduktan sonra eski kolonu sonraki yayında kaldırın — aksi hâlde anlık geri dönüş şema uyuşmazlığından çöker.
- **Geri dönüş sonrası aynı betiği tekrar çalıştırın:** Önceki dağıtım kimliğine döndükten sonra geri yüklenen belgeyi ve her iki varlık neslini aynı canlı geri okuma betiğiyle yeniden doğrulayın.

## Sıkça Sorulan Sorular

### Yeşil bir CI derlemesi web yayınının doğrulandığını göstermek için neden yetmez?

CI, gerçek DNS kayıtlarınız, CDN önbellek kurallarınız, özel alan adı bağlamalarınız, kurulu Service Worker’lar ve yayından önce açılmış ziyaretçi sekmeleri olmadan izole bir kapsayıcıda çalışır. Yayın, yalnızca canlı özel alan adından yapılan bağımsız geri okuma beklenen Git revizyonu ve dağıtım kimliğiyle eşleştiğinde doğrulanmış sayılır.

### Sürüm kayması (deployment version skew) nedir ve nasıl test edilir?

Sürüm kayması, ziyaretçinin tarayıcısında yayından önce yüklenmiş eski HTML/JS paketinin yeni dağıtılmış köken sunucudan gecikmeli dosya parçaları veya değişmiş API uçları istemesiyle oluşur. Yayından önce açık bıraktığınız bir sekmede sonradan yüklenen bir arayüz modülünü tetikleyip önceki hash’li varlıkların hâlâ doğru Content-Type ve HTTP 200 ile döndüğünü kontrol ederek test edebilirsiniz.

### Her web yayınından sonra tüm CDN önbelleğini temizlemeli miyim?

Hayır. Tüm küresel uç önbelleği tek seferde silmek, yoğun trafikte tüm edge düğümlerinin aynı anda köken sunucunuza yüklenmesine (cache stampede) yol açar. Statik dosyalarda içerik hash’li adlandırma ve `Cache-Control: public, max-age=31536000, immutable`, HTML belgelerinde ise kısa `s-maxage` + `stale-while-revalidate` kullanmak global purge gerektirmeden temiz geçiş sağlar.

### Canlı ortamda kimlik doğrulama ve ödeme sayfaları güvenle nasıl doğrulanır?

Giriş, ödeme ve rezervasyon yollarında canlı kontrolleri yalnızca salt okunur denetimlerle (HTTP durum kodu, `Cache-Control: no-store`, CSP başlıkları ve temel HTML yapısı) sınırlı tutun. Veri yazan uçtan uca akışları sentetik oturumlar ve test modlu ödeme sağlayıcılarıyla izole önizleme ortamında test edin.

### Veritabanı migrasyonları anlık geri dönüşü (instant rollback) nasıl etkiler?

Yeni yayın, önceki uygulama sürümünün hâlâ sorguladığı bir kolonu siler veya değiştirirse, anlık dağıtım geri dönüşü hemen çalışma zamanı hataları üretir. Expand-and-contract desenini izleyerek yeni şema alanlarını önce geriye uyumlu biçimde ekleyin, eski kolonları ise ancak sonraki bir yayında temizleyin.
