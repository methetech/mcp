# Cloudflare DNS, önbellek ve Edge’i denetleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/cloudflare-dns-onbellek-ve-edge-yonetimi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-cloudflare-dns-cache-and-edge/](../../en/help/help-cloudflare-edge.md)  
> **MCP `doc_id`:** `help-cloudflare-edge` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Zone sağlığını okuyun; DNS, önbellek, güvenlik, yönlendirme ve Turnstile değişikliklerini açık onay sınırlarıyla önizleyin.

---

## Kesin zone’u inceleyin

Onaylı bağlantısı olan çevrimiçi GDP Node’da `inspect_cloudflare_edge` kullanın. `audit_zone_health` öncesinde zone’ları listeleyip kesin kimliği belirleyin. Gerektikçe DNS, zone/önbellek ayarları, SSL sertifika paketleri, WAF ve yönlendirme kuralları, özel sayfalar, Turnstile sitekey’leri (gizli anahtarlar değil), analiz özetleri ve denetim günlüklerini okuyun. Okumayla başlayın; hesap erişimi tüm alan adlarında değişiklik yetkisi değildir.

## Kesin harici değişikliği önizleyin

İnceleme aracıyla DNS kayıt ekleme/güncelleme/silme, URL önbelleğini temizleme, önbellek/zone ayarları, WAF kuralı, yönlendirme kuralı veya Turnstile widget oluşturmayı önizleyin. Açık bağlantı ve UUID v4 istek kimliği belirtin; kesin zone, kayıt, kural ya da URL listesini ve SHA-256 değerini inceleyin. `manage_cloudflare_edge` ile ancak aynı istek kimliği ve hash kullanılarak uygulayın. Apex, MX ve NS DNS değişiklikleri, üretim ve yıkıcı işlemler açık yerel hash onayı gerektirir. Önizleme sağlayıcıda değişiklik yapmaz.

## Doğrulayın ve belirsiz sonucu uzlaştırın

`get_change_receipt` sonucunu, ardından uygun güncel DNS/ayar/kural veya widget envanterini okuyun. Gerektiğinde dış DNS çözümlemesini veya gerçek genel yanıtı ayrıca doğrulayın; sağlayıcı kabulü tüm dünyada DNS yayılımını veya önbellek davranışını garanti etmez. Belirsiz sonuçta yıkıcı işlemi tekrarlamak yerine isteği uzlaştırın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
