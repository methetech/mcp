# Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gorselleri-ve-yerel-onizleme-sayfalarini-inceleme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/inspect-images-and-local-preview-pages/](../../en/help/help-visual-repository-inspection.md)  
> **MCP `doc_id`:** `help-visual-repository-inspection` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Metaveri, görsel grubu, kırpma veya deterministik karşılaştırma seçin; dağıtım varsaymadan onaylı loopback önizlemesi yakalayın.

---

## Çalışma alanı görsellerini keşfedin ve inceleyin

`list_images`, Git durumu, doğrulama, boyut, hash ve kopya grupları bulunan sınırlı imleçli, içeriksiz envanter döndürür. Gerektiğinde yol öneki, boyut veya duruma göre filtreleyin. `inspect_image`, görsel baytları veya Base64 olmadan metaveri verir. Açıkça etkinleştirilmiş rotada güvenli depo göreli PNG/JPEG yolları izlenmeyen veya yok sayılan dosyaları da kapsayabilir; mutlak yollar, dizin dışına çıkma, sembolik bağlantılar, GDP iç durumu ve hassas konumlar reddedilir.

## Okuyun, kırpın ve karşılaştırın

`read_image` yerel türlendirilmiş görsel içeriği döndürür. Çoklu görsel için `read_images` kullanın (sıralı en çok on, ya hep ya hiç, normalleştirilmiş tekrar yol yok, toplam sınırlar var). `read_image_region`, kaynağı değiştirmeden veya EXIF yönünü kendiliğinden uygulamadan sınırlı ham piksel kırpmasını PNG olarak döndürür. `compare_images` kendiliğinden yeniden boyutlandırmadan deterministik hash, boyut, piksel/alpha, MAE/RMSE ve algısal metrikleri bildirir. Eşleşen hash, boyut veya puan tek başına tasarım kalitesi değerlendirmesi değildir.

## Yerel önizlemeyi yakalayın ve inceleyin

Onaylı önizleme hizmetini başlatıp gerçek hazır durumunu bekleyin. `capture_page_image`, açıkça belirtilmiş onaylı porta sahip loopback HTTP kabul eder; query veya fragment kullanılmaz. Görünüm boyutu, ölçek, sınırlı bekleme ve açık/koyu şema seçin. PNG 700 KB ile sınırlıdır. Rastgele dış siteleri yakalamaz ve kamusal dağıtımı kanıtlamaz.

Ayrı `transform_image_asset` ve `submit_image_asset` sözleşmeleri, depo dosyalarını değiştirmek yerine inceleme öğeleri hazırlar. İncelenen hesap-düğüm rotasında bu iki sözleşme görünür fakat yürütmeye uygun değildi. Canlı rotanızı ve inceleme yüzeyini doğrulayın; katalog kaydından uygulama sözü vermeyin. Ekran görüntüsü veya görsel baytlarını paylaşmadan önce hassas içeriği inceleyin.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
