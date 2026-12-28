# GDP Araçları: GÖRSEL VARLIK VE EKRAN GÖRÜNTÜSÜ (9 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-visual.md)  
> **MCP `doc_id`:** `gdp-tools-visual` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

GÖRSEL VARLIK VE EKRAN GÖRÜNTÜSÜ grubundaki 9 GDP aracı: list_images, inspect_image, read_image, read_images, read_image_region, compare_images, capture_page_image, transform_image_asset, submit_image_asset.

---

GDP Tool Atlas grubu **GÖRSEL VARLIK VE EKRAN GÖRÜNTÜSÜ** kapsamındaki **9 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## list_images

Çalışma alanındaki görsel dosyalarını uzantı, en-boy oranı veya kopya durumuna göre ham bayt aktarmadan listeler.

- **Politika Sınırı:** Yetkili depo içinde salt okunur görsel dökümü alır; görselleri değiştirmez veya dışarı aktarmaz.
- **Girdiler:** İsteğe bağlı: extensions, aspect_ratio, duplicate_only, include_tracked, include_ignored, cursor.
- **Çıktılar:** Hafif üst verilerle sayfalanmış çalışma alanı görsel yolları listesi.
- **İş Akışı Rolü:** Üst veri incelemesi veya toplu görsel okuma öncesi depodaki tüm ekran görüntüsü ve ikonları bulur.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)

## inspect_image

Depodaki bir PNG veya JPEG dosyasını doğrular; Base64 aktarmadan boyut, format, renk bilgisi ve dosya özetini döner.

- **Politika Sınırı:** GDP Desktop görsel oturum iznine bağlı salt okunur üst veri okumasıdır; yol aşımını ve hassas dizinleri engeller.
- **Girdiler:** Zorunlu: path. İsteğe bağlı: repo_id.
- **Çıktılar:** Genişlik, yükseklik, bayt boyutu, format, renk/alfa bilgisi ve SHA-256 özeti.
- **İş Akışı Rolü:** Piksel incelemesine geçmeden önce görsel çözünürlük ve boyutlarını düşük maliyetle denetler.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)

## read_image

Seçili depodaki güvenli bir PNG veya JPEG dosyasını görsel inceleme için yerel görsel içerik olarak döner.

- **Politika Sınırı:** GDP Desktop açık izniyle salt okunur çalışır; mutlak yol, dış sembolik bağ ve dahili sistem dosyalarını reddeder.
- **Girdiler:** Zorunlu: path. İsteğe bağlı: repo_id.
- **Çıktılar:** Doğrulanmış boyut ve özet bilgisiyle birlikte yerel tipli görsel içeriği.
- **İş Akışı Rolü:** Yapay zeka istemcisinin yerel depodaki ekran görüntüsünü veya tasarımı doğrudan görsel olarak incelemesini sağlar.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)

## read_images

En fazla 10 depo PNG veya JPEG dosyasını sıralı ve tek seferlik atomik bir çağrıda okur.

- **Politika Sınırı:** Toplam bayt, piksel ve yinelenen yol sınırlarını koruyan salt okunur toplu görsel okumasıdır.
- **Girdiler:** Zorunlu: paths (1-10 benzersiz görsel yolu). İsteğe bağlı: repo_id.
- **Çıktılar:** Her görselin boyut ve özetiyle birlikte sıralı yerel görsel içerik dizisi.
- **İş Akışı Rolü:** Çoklu tema veya çoklu ekran boyutu görsel setlerini tek turda birlikte incelemeyi sağlar.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)

## read_image_region

Depodaki bir PNG veya JPEG görselinin belirtilen piksel bölgesini küçültmeden ham kırpma olarak döner.

- **Politika Sınırı:** Salt okunur bölge kırpmasıdır; kaynak dosyayı asla değiştirmez ve EXIF yönlendirmesini bozmaz.
- **Girdiler:** Zorunlu: path, x, y, width, height. İsteğe bağlı: output_width, output_height, repo_id.
- **Çıktılar:** İstenen koordinat kutusuna karşılık gelen yerel PNG kırpma görseli.
- **İş Akışı Rolü:** Yüksek çözünürlüklü ekran görüntülerinde tipografi, kenarlık veya ikon hizalamasını yakınlaştırıp denetler.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)

## compare_images

Depodaki iki PNG veya JPEG görseli yeniden boyutlandırmadan karşılaştırır; piksel ve algısal fark metriklerini hesaplar.

- **Politika Sınırı:** Deterministik salt okunur karşılaştırmadır; iki görsel dosyadan hiçbirini değiştirmez.
- **Girdiler:** Zorunlu: left_path, right_path. İsteğe bağlı: repo_id.
- **Çıktılar:** SHA-256 eşleşmesi, boyut uyumu, değişen piksel oranı, alfa farkı, MAE/RMSE ve algısal benzerlik puanları.
- **İş Akışı Rolü:** Değişiklik öncesi ve sonrası arayüz görüntülerini sayısal olarak karşılaştırarak görsel regresyonu kanıtlar.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)

## capture_page_image

Seçili GDP Desktop üzerinde izinli bir yerel loopback HTTP önizleme adresinden temiz PNG ekran görüntüsü alır.

- **Politika Sınırı:** Yalnızca onaylı yerel loopback portlarında taze ve yalıtılmış tarayıcı profiliyle çalışır; dış sitelere çıkamaz.
- **Girdiler:** Zorunlu: url (açık portlu yerel loopback adresi). İsteğe bağlı: viewport_width, viewport_height, color_scheme, device_scale_factor, delay_ms, repo_id.
- **Çıktılar:** Ekran boyutu ve renk teması üst verisiyle birlikte işlenmiş PNG ekran görüntüsü.
- **İş Akışı Rolü:** Görsel QA için yerel geliştirme sunucusundan masaüstü, mobil, açık ve koyu tema görüntüleri yakalar.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)

## transform_image_asset

Deterministik görsel dönüştürme adımlarını (kırpma, boyutlandırma, format dönüşümü) uygulayıp GDP Desktop inceleme kaydı oluşturur.

- **Politika Sınırı:** Yalnızca önizleme ve inceleme kaydı hazırlar; GDP Desktop üzerinden açıkça uygulanmadan depo dosyasına yazmaz.
- **Girdiler:** Zorunlu: source_path, operations, target_path. İsteğe bağlı: operation, overwrite, idempotency_key, repo_id.
- **Çıktılar:** Yerel önizleme görseli, kalıcı görsel inceleme kaydı kimliği ve çıktı boyut/format bilgisi.
- **İş Akışı Rolü:** Küçük resim, kırpılmış ekran görüntüsü veya boyutlandırılmış görselleri insan onayına hazırlar.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)

## submit_image_asset

Bir görsel varlığı doğrulayıp özel GDP alanında hazırlar ve depoya alınmak üzere yerel inceleme kaydı oluşturur.

- **Politika Sınırı:** Yalnızca yalıtılmış GDP alanında bekletir; GDP Desktop açık uygulama onayı olmadan depoda dosya yazmaz.
- **Girdiler:** Zorunlu: target_path. İsteğe bağlı: data_base64, source_path, source_repo_id, overwrite, idempotency_key, source_metadata, repo_id.
- **Çıktılar:** Kalıcı inceleme kaydı kimliği, doğrulanmış format/özet bilgisi ve hedef yol durumu.
- **İş Akışı Rolü:** Üretilen ikon, diyagram veya medya varlıklarını yerel depo inceleme kuyruğuna güvenle aktarır.
- **Kullanım rehberi:** Depo görsellerini inceleyin ve yerel önizlemeleri yakalayın (`help-visual-repository-inspection`)
