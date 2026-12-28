# Cloudflare D1 satırlarını ve Pages dağıtım tanılamasını inceleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/cloudflare-d1-satirlari-ve-pages-dagitimlarini-dogrulama/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/verify-cloudflare-d1-rows-and-pages-deployments/](../../en/help/help-cloudflare-rows-and-deployment-diagnostics.md)  
> **MCP `doc_id`:** `help-cloudflare-rows-and-deployment-diagnostics` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Belirsiz yazımları tekrarlamadan sınırlı satır okumaları, karşılaştırmalı satır önizlemeleri ve onaylı üretim dağıtım tanılamasını kullanın.

---

## Veri okumadan önce onaylı tabloyu inceleyin

Kesin onaylı düğüm ve Cloudflare bağlantısıyla `inspect_cloud` kullanın. list_d1_databases ve inspect_d1_schema veritabanını ve şemayı belirler. query_d1_rows yerelde onaylı tablo/sütunlardan en çok 50 satır, 16 seçili sütun ve dört eşitlik filtresi döndürür. Bu sınırlı okuma rastgele SQL veya özel müşteri verisi açıklama yetkisi vermez. Daha geniş SELECT incelemesinde ayrı kapsamlı `inspect_cloudflare_d1_pages` sözleşmesini kullanın.

## Tek satır değişikliğini önizleyip karşılaştırmalı yazımı doğrulayın

Genel sağlayıcı aracı kesin bir birincil anahtar ekleme, güncelleme veya silme işlemi için preview_d1_row_change sunar. Yeni UUID v4 request_id, kesin onaylı tablo/anahtar, ekleme/güncellemede değerler ve güncelleme/silmede beklenen güncel değerleri sağlayın. Öngörülen etkiyi ve hash’i inceleyin. Yalnızca yerel onaydan sonra `change_cloud` ile apply_d1_row_change, aynı girdiler ve kesin SHA-256 kullanın. Karşılaştırmalı yazma önkoşulu eski satır değerlerine karşı korur; genel migrasyon veya toplu yazma yeteneği değildir. Kurtarma gerekip gerekmediğini belirlemeden get_d1_row_receipt ve güncel satır durumunu okuyun.

## Dağıtım kanıtını ve canlı sunumu ayrı inceleyin

Onaylı Pages projesi için list_pages_deployments, get_pages_deployment, get_pages_deployment_logs ve get_pages_binding_inventory sınırlı üretim metaverisi ve filtrelenmiş build tanılaması verir. Bağ metaverisi gizli değer değildir. Kesin dağıtım kimliği ve güncel projeyi eşleştirin; başarılı sağlayıcı dağıtımı istenen genel URL’nin beklenen içeriği sunduğunu kanıtlamaz. Kamusal sunumu ayrıca doğrulayın; zaman aşımına uğramış satır yazımını veya dağıtımı tekrar etmeyin.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
