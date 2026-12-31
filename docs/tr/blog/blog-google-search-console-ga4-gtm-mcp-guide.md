# MCP ile Google Search Console, GA4, GTM ve Merchant Center Rehberi

> **Canlı Kanonik Sayfa:** https://methe.tech/blogum/google-search-console-ga4-gtm-mcp-rehberi/  
> **İngilizce Sürüm:** [https://methe.tech/blog/google-search-console-ga4-gtm-mcp-guide/](../../en/blog/blog-google-search-console-ga4-gtm-mcp-guide.md)  
> **MCP `doc_id`:** `blog-google-search-console-ga4-gtm-mcp-guide` · **Koleksiyon:** `blog` · **Güncelleme:** 2026-12-30

Beş ayrı sekme ve hesap değiştirme angaryasını 13 saniyelik 4 cepheli URL denetimine, çoklu hesap OAuth izolasyonuna ve SHA-256 korumalı değişikliklere indirin.

---

## Google Search Console & GA4 MCP Sunucusu Nedir?

Bir **Google Search Console, GA4 ve GTM MCP sunucusu**, Google'ın resmi okuma ve yazma API'lerini—Search Console (`webmasters`), Google Analytics 4 Data & Admin (`analytics.readonly`), Tag Manager (`tagmanager.*`), PageSpeed Insights v5, CrUX v1, Merchant API v1 ve İşletme Profili—**Model Context Protocol (MCP)** üzerinden doğrudan ChatGPT, Claude, Codex ve Google Antigravity gibi yapay zekâ asistanlarına açar. Birden fazla Google hesabından CSV dışa aktarıp sohbete ekran görüntüsü yapıştırmak yerine, asistanınız canlı indeksleme, canonical, Core Web Vitals, GA4 performansı ve GTM container durumunu yerel kod tabanınızla aynı anda sorgular.

[Git Diff Patcher (GDP)](https://mcp.methe.tech/tr/gdp) içinde dört Google aracı (`inspect_google_web`, `manage_google_web`, `inspect_google_commerce`, `manage_google_commerce`) doğrudan `https://mcp.methe.tech/gdp/mcp` üzerinden **barındırılan (hosted) MCP araçları** olarak çalışır — yerel API anahtarı, kırılgan tarayıcı kazıması veya Restricted CASA kapsamı (Gmail / tam Drive erişimi) gerektirmez. Ayrıntılı yetenek kapsamı için [Google Web Ölçüm ve Analiz](https://methe.tech/yardim/gdp/google-web-olcum-ve-analiz/) ile [Google Merchant ve İşletme Profili Denetimi](https://methe.tech/yardim/gdp/google-merchant-ve-isletme-profili-denetimi/) rehberlerine bakabilirsiniz.

## Sekme ve Hesap Hamallığı Teknik SEO'yu Neden Yavaşlatır?

Organik trafikte düşüş gördüğünüzde tek bir URL'yi gerçekten teşhis etmek normalde beş ayrı ekran açmayı gerektirir:

1. **PageSpeed Insights / CrUX:** Mobil LCP, CLS, TBT, TTFB ve gerçek kullanıcı saha verisi.
2. **Search Console URL Denetimi:** Sayfa indeksli mi, `robots.txt` izin veriyor mu, son tarama tarihi ne ve Google'ın seçtiği canonical sizin tanımladığınız canonical ile örtüşüyor mu?
3. **Search Console Performans:** Sorgu bazlı tık, gösterim, CTR, pozisyon ve anahtar kelime yamyamlığı (keyword cannibalization).
4. **Google Analytics 4:** Aynı yolun oturum, aktif kullanıcı, hemen çıkma ve dönüşüm metrikleri.
5. **Google Tag Manager:** Etiket, tetikleyici veya canlı container sürümünde sapma olup olmadığı.

Üstelik ajanslarda ve birden fazla ürün geliştiren ekiplerde bu mülklerin tamamı nadiren tek Google hesabında durur: kurumsal domain Workspace hesabında (`admin@sirket.com`), eski projelerin GSC/GA4/GTM mülkleri ise kişisel Gmail hesabında kalır.

## Üretim Ortamı İçin 4 Temel Mimari Değişmez

Tek bir Google API'sini saran basit bir MCP örneği bir öğleden sonrada yazılır; gerçek üretim sitelerinde güvenle çalışacak bir mimari ise dört katı kural gerektirir:

| Katman | Basit MCP Sarmalayıcı | GDP Hosted Google MCP Mimarisi |
|---|---|---|
| **Google hesapları** | Tek token yuvası; ikinci Gmail bağlayınca ilkinin üzerine yazar | Çoklu hesap OAuth (kullanıcı başına 8 hesaba kadar), satıra bağlı AES-256-GCM AAD ile izole |
| **Çapraz hesap okuma** | Hangi sitenin hangi Gmail'de olduğunu bilmezseniz HTTP 403 verir | Tek çağrıda paralel tarama (`gsc_list_sites`, `ga4_list_properties`, `gtm_inspect`) + salt-okunur `403`/`404` otomatik yönlendirme |
| **Yazma işlemleri** | Her komutta doğrudan yazar; yanlış mülke müdahale riski yüksek | Katı **fail-closed**: 2+ hesap varsa açık `account` zorunlu + `(user, account, operation, payload)` mühürlü SHA-256 `preview → apply` |
| **Büyük yanıtlar** | Ağır Lighthouse / Merchant yanıtlarında `512 KB` çökmesi veya ham `HTTP 0` | Google `fields=` kısmi yanıt filtresi (~1 MB → ~4 KB) + 3 katmanlı streaming koruma (`512 KB` otomatik sıkıştırma, `4 MB` akış iptali, tipli `RESPONSE_TOO_LARGE` / `UPSTREAM_TIMEOUT`) |

Bu sınırlar, [Hizmet Olarak Ajan (AaaS)](https://methe.tech/blogum/hizmet-olarak-ajan-aaas/) yazımızda ele aldığımız salt-okunur inceleme ile açık onaylı yazma ayrımının doğrudan canlı uygulamasıdır.

## 13 Saniyede 4 Cepheli URL Denetimi (`audit_url_full`)

Dört ayrı aracı sırayla çağırıp JSON birleştirmek yerine `inspect_google_web(operation="audit_url_full")` dört bağımsız kanıt düzlemini aynı anda paralel çalıştırır:

- **Laboratuvar & Saha Performansı (`pagespeed_crux`):** Google'ın `fields=` kısmi yanıt filtresiyle PageSpeed Insights v5 (Performance, SEO, Accessibility, LCP, CLS, TBT, FCP, TTFB) + açık `url` / `origin` / `unavailable` kapsam etiketli CrUX verisi.
- **İndeksleme & Canonical Doğrulama (`gsc_inspect_url`):** `userCanonical` ile `googleCanonical` değerlerini karşılaştırır, uyuşmazlık varsa `canonical_mismatch_detected` uyarısı üretir.
- **URL Bazlı Arama Sorguları (`gsc_query_analytics`):** `dataState: "all"` ile taze PST gün verisi dâhil sorgu analizi ve opsiyonel otomatik cannibalization tespiti (`detect_cannibalization: true`).
- **GA4 Sayfa Performansı (`ga4_run_report`):** Kesin `pagePath` filtresiyle metrikleri çeker; GSC'nin ~2 günlük kesinleşme gecikmesi ile GA4'ün bugünü kapsayan penceresi arasındaki farkı şeffaf biçimde raporlar.

Sitenin Search Console mülkü kurumsal hesapta, GA4 mülkü kişisel Gmail hesabında olsa bile `audit_url_full` her iki düzlemi tek turda bağımsız çözer.

## 3 Adımda Kurulum

1. **Yapay zekâ istemcinizi GDP MCP'ye bağlayın:** [ChatGPT](https://methe.tech/yardim/gdp/chatgptyi-gdpye-baglama/), [Claude](https://methe.tech/yardim/gdp/claudeu-gdpye-baglamak/), Codex veya [Google Antigravity](https://methe.tech/yardim/gdp/antigravity-gdp-baglantisi/) istemcinizi `https://mcp.methe.tech/gdp/mcp` uç noktasına bağlayın.
2. **Yalnızca gereken yetki paketlerini onaylayın:** `manage_google_web(operation="start_connect")` çağrısıyla kademeli paket seçin:
   - `web_growth_read` (Search Console okuma, GA4 okuma, GTM okuma)
   - `web_growth_write` (Search Console sitemap, GTM çalışma alanı düzenleme ve yayın)
   - `commerce_local_read` / `commerce_local_write` (Merchant API v1 ve Google İşletme Profili)
3. **İlk hesabın üzerine yazmadan ikinci Google hesabını ekleyin:** `start_connect` çağrısını tekrarlayın (opsiyonel `login_hint` ile). GDP her zaman Google hesap seçicisini (`prompt=select_account consent`) açar ve önceki bağlantılarınızı korur.

## Canlı Veriden Doğrudan Doğrulanmış Koda Uzanan Teşhis Akışı

Google MCP sunucusunu [GDP](https://mcp.methe.tech/tr/gdp) gibi yerel kod kontrol düzlemiyle birleştirmenin gerçek gücü **ölçüm ile düzeltme arasındaki kopukluğu kaldırmasıdır**:

1. `gsc_query_analytics(dimensions=["date"])` ile gerçek sıralama düşüşünü geçici discovery dalgalarından veya henüz bitmemiş PST gününden ayırın.
2. `gsc_query_analytics(dimensions=["query", "page"], detect_cannibalization=true)` ile birbirini yiyen URL'leri ve ilk 5'te olduğu hâlde yanlış snippet yüzünden %1'in altında CTR alan sayfaları yakalayın.
3. `gsc_inspect_url` ile sessiz canonical ve yapılandırılmış veri çatışmalarını (örneğin HTML canonical `/blog/yazi` derken JSON-LD `WebPage` ve `BreadcrumbList`'in 301 yönlendirmeli `/blog/yazi/` basması gibi) ortaya çıkarın.
4. Aynı oturum içinde yerel deponuzdaki şablonu veya edge katmanını düzeltip test edin, yayınlayın ve [web yayınını doğrulama rehberimizdeki](https://methe.tech/blogum/web-yayinini-dogrulama/) adımlarla canlı HTML ve sitemap çıktısını doğrulayın.

## Google MCP hakkında sık sorulan sorular

### Google MCP için CASA güvenlik denetimi veya kısıtlı Gmail/Drive izni gerekiyor mu?

Hayır. GDP'nin Google Platform yetki paketleri kısıtlı (Restricted) kapsamları (`gmail.*`, tam `drive`/`drive.readonly` ve Indexing API) kesinlikle dışarıda bırakır. Search Console (`webmasters`) hassas olmayan (Non-sensitive), GA4 ve GTM ise Sensitive kapsamdır.

### Kurumsal Google Workspace hesabımı ve kişisel Gmail hesabımı aynı anda bağlayabilir miyim?

Evet. GDP, kullanıcı başına 8'e kadar Google hesabını ayrı satır-bağlı AES-256-GCM AAD şifrelemesiyle saklar. Keşif çağrıları tüm hesapları paralel tarar, salt-okunur çağrılar HTTP `403`/`404` durumunda otomatik diğer hesaba geçer; yazma işlemlerinde ise SHA-256 onay özetine bağlı kesin `account` verilmeden hiçbir değişiklik uygulanmaz.

### Google'dan 2 MB'lık bir Lighthouse veya Merchant Center yanıtı gelirse ne olur?

GDP'nin akış (streaming) yanıt koruması `512 KB – 4 MB` arasındaki yanıtları `auto_compacted` ve `truncated_arrays` metaverisiyle otomatik sıkıştırarak ajana kullanılabilir JSON döndürür; `4 MB` üstündeki akışları ise RAM şişmeden anında iptal edip `RESPONSE_TOO_LARGE` teşhisiyle sayfalama önerisi verir.
