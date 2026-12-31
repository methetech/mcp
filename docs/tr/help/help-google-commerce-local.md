# Google Merchant ve İşletme Profili’ni denetleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/google-merchant-ve-isletme-profili-denetimi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/audit-google-merchant-and-business-profile/](../../en/help/help-google-commerce-local.md)  
> **MCP `doc_id`:** `help-google-commerce-local` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Ürün sorunlarını, ticaret raporlarını, konumları ve yorumları inceleyin; onaylı ürün ve genel profil değişikliklerini önizleyin.

---

## Uygun Google kaynaklarını yetkilendirin

`inspect_google_commerce` ve `manage_google_commerce` araçlarını keşfedin. Bağlantı ve artımlı yetenek paketi yetkilendirmesi Google Web bağlantı akışını kullanır. Kesin Merchant hesabını ve İşletme Profili hesabı/konumunu, her okuma veya yazma izninin verilip verilmediğini doğrulayın. Araç sözleşmesinin yayımlanmış olması işletmenizin Google tarafından onaylandığını kanıtlamaz.

## Ürünleri ve yerel görünürlüğü denetleyin

`audit_merchant_disapprovals` ilgili ürün sorunlarını birleştirir; odaklı kanıt için `merchant_list_products`, `merchant_query_reports` (sınırlı rapor hazır ayarları) ve `merchant_list_promotions` kullanın. `audit_local_presence`, `gbp_list_locations`, `gbp_list_reviews`, `gbp_performance` ve `gbp_list_qanda_posts` yerel görünürlüğü inceler. Müşteri gizliliğini, API erişimini ve sayfalamayı gözetin; kısmi liste tam işletme envanteri değildir.

## Genel değişiklikleri uygulamadan önce inceleyin

`preview_commerce_change`, ürün oluşturma/güncelleme, promosyon, yoruma yanıt, gönderi oluşturma/güncelleme veya çalışma saatleri için yazmasız hash hazırlar. Müşterilere gösterilecek içeriği, hesap/konum veya ürünü, tarihleri, fiyatları ve ifadelerin gerçekliğini kontrol edin. Yetkilendirme sonrasında `manage_google_commerce` üzerindeki karşılık gelen `apply_*` işlemini kesin `approval_sha256` ve tekilleştirme için idempotency anahtarıyla kullanın. Güncel okumalar ve sağlayıcı durumuyla doğrulayın; kabul edilmek ürün onayı veya genel görünüm kanıtı değildir. Belirsiz sağlayıcı sonucunda tekrar çalıştırmadan önce uzlaştırın. Google Search Console, GA4, GTM, Merchant Center ve İşletme Profili genelinde uçtan uca üretim mimarisi için [Google MCP rehberimize](https://methe.tech/blogum/google-search-console-ga4-gtm-mcp-rehberi/) göz atın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
