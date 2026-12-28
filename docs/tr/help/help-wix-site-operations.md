# Yetkili Wix sitelerini inceleyin ve yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/wix-sitelerini-inceleme-ve-yonetme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/inspect-and-manage-wix-sites/](../../en/help/help-wix-site-operations.md)  
> **MCP `doc_id`:** `help-wix-site-operations` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Wix’i bağlayın, sınırlı site kaynaklarını denetleyin; içerik, medya ve yayın değişikliklerini uygulamadan önce önizleyin.

---

## Wix’i bağlayın ve kesin siteyi denetleyin

`inspect_wix` ve `manage_wix` araçlarını keşfedin. `connection_status` okuyun; gerekirse `manage_wix.start_connect` ile tarayıcı yetkilendirme akışını kullanın. `list_sites` ve `site_context` ile kesin erişilebilir siteyi belirleyin. `audit_site_overview`, ürün, sipariş, koleksiyon ve sayfaların sınırlı anlık görünümünü sağlar. Hedefli okuma için CMS öğesi, blog yazısı, kişi, rezervasyon, SEO ve yönlendirme gibi türlendirilmiş koleksiyonlarda `read_site_resource` kullanın. Wix geliştirici belgeleri için `search_docs` kullanın. Her koleksiyon yazılabilir değildir; müşteri verisi ve sayfalamayı gözetin.

## İstenen değişikliği önizleyin

`preview_site_content_update`, `preview_media_upload` ve `preview_site_lifecycle`, Wix’i değiştirmeden eşleşen SHA-256 değerleri hesaplar. Kesin kaynağı, siteyi, alanları ve medya girdisini inceleyin. `manage_wix` ürün/CMS/blog/kişi/SEO/yönlendirme alanlarında türlendirilmiş güncellemeleri, Media Manager’a görsel aktarımını ve seçili site yaşam döngüsü işlemlerini destekler. İstenen etki yetkilendirildikten sonra uygun `apply_*` işlemini kesin `approval_sha256` ile gönderin. Yaşam döngüsü uygulaması ayrıca `confirm_external_publish=true` ister; bunu sıradan önizleme değil gerçek harici yayın sınırı olarak görün.

## Tekrarlı gönderim yapmadan doğrulayın

Dönen etkiyi okuyup kesin site kaynağını veya yaşam döngüsü durumunu yeniden okuyun. Başarılı medya aktarımı görselin sayfada kullanıldığını, yaşam döngüsü yanıtı ise istenen sayfanın herkese açık olduğunu kanıtlamaz. Sonuç belirsizse yeniden göndermeden önce inceleyin. Disconnect işlemini yalnızca yetkili bağlantıyı kaldırmak istediğinizde kullanın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
