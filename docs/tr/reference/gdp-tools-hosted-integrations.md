# GDP Araçları: BARINDIRILAN WEB VE TİCARET BAĞLANTILARI (6 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-hosted-integrations.md)  
> **MCP `doc_id`:** `gdp-tools-hosted-integrations` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

BARINDIRILAN WEB VE TİCARET BAĞLANTILARI grubundaki 6 GDP aracı: inspect_wix, manage_wix, inspect_google_web, manage_google_web, inspect_google_commerce, manage_google_commerce.

---

GDP Tool Atlas grubu **BARINDIRILAN WEB VE TİCARET BAĞLANTILARI** kapsamındaki **6 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## inspect_wix

Yetkili Wix siteleri, uygulamaları, ürünler, siparişler, CMS, sayfalar, SEO, randevular ve ilgili kaynakları inceler; tipli değişiklikleri önizler.

- **Politika Sınırı:** Salt okunur inceleme veya önizleme; kullanıcı yetkilendirmesi ve sınırlı kaynak kapsamı.
- **Girdiler:** operation; gerektiğinde site_id, resource_kind, item_id, query veya önizleme alanları.
- **Çıktılar:** Bağlantı durumu, sınırlı kaynaklar, denetim özeti veya approval_sha256.
- **İş Akışı Rolü:** Yetkili değişiklik öncesi Wix sitesini denetle.
- **Kullanım rehberi:** Yetkili Wix sitelerini inceleyin ve yönetin (`help-wix-site-operations`)

## manage_wix

Wix OAuth bağlantısını kurar/keser veya önizlenmiş içerik güncellemeleri, medya içe aktarımı ve site yaşam döngüsü değişiklikleri uygular.

- **Politika Sınırı:** Değişikliklerde kesin önizleme approval_sha256; dış yayın için açık onay gerekir.
- **Girdiler:** operation; gerektiğinde approval_sha256, site_id, fields, lifecycle_action, confirm_external_publish.
- **Çıktılar:** Bağlantı geçişi veya değişiklik sonucu.
- **İş Akışı Rolü:** Önizle, yetki al, uygula ve sonucu uzlaştır.
- **Kullanım rehberi:** Yetkili Wix sitelerini inceleyin ve yönetin (`help-wix-site-operations`)

## inspect_google_web

PageSpeed/CrUX, Search Console, GA4 ve Tag Manager okur; URL ve GTM sağlığını (duraklatılmış etiketleri eksik gerçek zamanlı uyarılardan ayıran tag_firing_breakdown ile) denetler; değişiklikleri önizler.

- **Politika Sınırı:** Yazma yapmaz; kamuya açık CrUX verisi OAuth kapsamındaki hesap verisinden ayrıdır.
- **Girdiler:** operation; url, site_url, property_id, hesap/container/workspace kimlikleri veya önizleme alanları.
- **Çıktılar:** Performans, indeksleme, analitik veya etiket tetiklenme tanıları; önizleme onay özeti.
- **İş Akışı Rolü:** Değişiklikten önce web performansı ve büyümeyi teşhis et.
- **Kullanım rehberi:** Google ile web performansı ve ölçüm denetimi (`help-google-web-measurement`)

## manage_google_web

Artımlı Google yetenek paketlerini yetkilendirir veya önizlenmiş Search Console site haritası ve GTM taslak/yayın değişikliklerini uygular.

- **Politika Sınırı:** Değişiklikler eşleşen approval_sha256 gerektirir; canlı GTM yayını confirm_live_js_publish ister.
- **Girdiler:** operation; packs veya approval_sha256 ve işleme özgü alanlar.
- **Çıktılar:** OAuth veya değişiklik sonucu.
- **İş Akışı Rolü:** Kesin site haritası veya etiket işlemini önizle ve yetkilendir.
- **Kullanım rehberi:** Google ile web performansı ve ölçüm denetimi (`help-google-web-measurement`)

## inspect_google_commerce

Merchant API v1 ürünleri, retleri, raporları ve promosyonları; Business Profile konumları, değerlendirmeleri, performansı, yerel gönderileri ve soru-cevapları inceler.

- **Politika Sınırı:** Salt okunur veya yazmasız önizleme, yetkili kapsamla sınırlı.
- **Girdiler:** operation; merchant_account_id, account_name, location_name, report_preset veya önizleme payload.
- **Çıktılar:** Ticaret/yerel görünürlük tanıları veya önizleme onay özeti.
- **İş Akışı Rolü:** Ürün retlerini ve yerel görünürlüğü denetle.
- **Kullanım rehberi:** Google Merchant ve İşletme Profili’ni denetleyin (`help-google-commerce-local`)

## manage_google_commerce

Önizlenmiş Merchant ürün/promosyon güncellemeleri veya Business Profile değerlendirme yanıtı, gönderi ve çalışma saati değişikliklerini uygular.

- **Politika Sınırı:** Değişiklikler için kullanıcı yetkili bağlantısı ve kesin approval_sha256 gerekir.
- **Girdiler:** operation, approval_sha256 ve işleme özgü ürün, promosyon, yorum, gönderi veya saat payload.
- **Çıktılar:** Sağlayıcı değişiklik sonucu.
- **İş Akışı Rolü:** Yalnızca incelenmiş ticaret veya yerel profil değişikliğini uygula.
- **Kullanım rehberi:** Google Merchant ve İşletme Profili’ni denetleyin (`help-google-commerce-local`)
