# GDP ile Wix Sites

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/wix/wix-sites  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/wix/wix-sites](../../en/integrations/gdp-with-wix-wix-sites.md)  
> **MCP `doc_id`:** `gdp-with-wix-wix-sites` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Yetki verdiğiniz Wix sitelerinde sayfaları, CMS koleksiyonlarını ve mağaza kaynaklarını inceleyin. İçerik, medya veya yayın değişikliğini uygulamadan önce önizleyin.

---

**Barındırılan site yönetimi** — Yetki verdiğiniz Wix sitelerinde sayfaları, CMS koleksiyonlarını ve mağaza kaynaklarını inceleyin. İçerik, medya veya yayın değişikliğini uygulamadan önce önizleyin.

## Teknik Bağlantı Özeti

- **Yön:** GDP Geçidi → Wix
- **Kanal:** `Hosted OAuth`
- **Kimlik Doğrulama:** Tarayıcıda Wix yetkilendirmesi
- **Yerel Yetki:** Seçili site, hesap izinleri ve değişikliğe özel onay
- **Anahtar GDP Araçları:** `inspect_wix`, `manage_wix`

## Nasıl Çalışır?

### 1. Doğru siteyi bulun

Wix hesabınızın erişebildiği siteleri listeleyin ve hedef site kimliğini doğrulayın.

### 2. Siteyi inceleyin

Sayfaları, CMS koleksiyonlarını, ürünleri ve siparişleri tek bir site incelemesinde görün.

### 3. İçeriği ve medyayı önizleyin

Seçili kaynaklardaki desteklenen güncellemeleri veya Media Manager’a aktarılacak görseli önizleyin.

### 4. Uygulayın ve doğrulayın

Değişikliği uygulamadan önce eşleşen onayı inceleyin. Yayın için dış etkiyi ayrıca onaylayın ve sunulan sayfayı kontrol edin.

## Adım Adım Kurulum

### 1. Wix’e bağlanın

Barındırılan bağlantıyı başlatın ve tarayıcıda doğru Wix hesabına yetki verin.

```text
manage_wix(operation="start_connect")
```

### 2. Siteyi seçin

Bağlantı durumunu kontrol edin ve yetkili siteleri listeleyin. Sonraki isteklerde tam site kimliğini kullanın.

```text
inspect_wix(operation="list_sites")
```

### 3. Site incelemesiyle başlayın

Sınırlandırılmış bir site özeti alın. Değişiklik gerektiğinde işlemi önce önizleyin ve uygulamadan önce tam sonucu onaylayın.

```text
inspect_wix(operation="audit_site_overview", site_id="<site-id>")
```

## Örnek Başlangıç İstemleri

- **Wix bağlantımı kontrol et:** "Wix bağlantı durumumu kontrol et ve bu bağlantıyla erişebildiğim sitelerin adlarını ve kimliklerini söyle."
- **Değişiklik öncesi siteyi incele:** "Seçili siteyi inspect_wix ile incele. Koleksiyon başına en fazla beş öğe alıp sayfaları, ürünleri, siparişleri ve CMS kapsamını özetle. Salt okunur çalış."

## Araçlar Arası Devir (Handoff) Senaryoları

### Wix sayfalarını arama verileriyle karşılaştırın
- **Akış:** Wix sayfaları → URL’leri eşleştirin → Search Console verileri
- Aynı Search Console mülküne yetki verdiyseniz Wix sayfa adreslerini arama verileriyle karşılaştırın.

### Yayınlanan sayfanın performansını kontrol edin
- **Akış:** Canlı Wix adresi → PageSpeed denetimi → İyileştirmeleri inceleyin
- Canlı Wix adresini kontrol ettikten sonra herkese açık sayfayı PageSpeed Insights ile inceleyin.

## Yerel Güvenlik ve Yetki Sınırları

- Wix OAuth, seçili hesaba yetki verir. Önizlemeyi uygulamak için eşleşen onay özeti, yayın için ayrıca açık onay gerekir.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Wix ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Yetkili Wix sitelerini inceleme ve değiştirme.

### Site incelemesi neleri okuyabilir?

Sınırlandırılmış özet, yetkili sitenin seçili sayfalarını, ürünlerini, siparişlerini ve CMS koleksiyonlarını okur.

### Önizleme sitemi yayına alır mı?

Önizleme siteyi değiştirmez. Yayın için eşleşen onay özeti ve açık yayın onayı gerekir.

### Site incelemesi kaç kayıt getirir?

İncelenen kaynak grubu başına 1 ile 25 arasında öğe isteyebilirsiniz. Özet, ilk kontrol içindir. Belirli bir koleksiyon, ürün veya siparişin ayrıntısı için ilgili kaynağı ayrıca okuyun.

### GDP, Wix Editor’da sayfa düzenimi değiştirebilir mi?

Bu bağlantı, mağaza ürünleri, CMS öğeleri ve SEO ayarları gibi belirli alanları güncelleyebilir. Görsel düzen değişikliklerini Wix Editor veya Wix Studio’da yapın.

### Bir Wix siparişinin durumunu değiştirebilir miyim?

Bu entegrasyonla siparişleri inceleyebilirsiniz. Gönderim, iade ve diğer sipariş işlemlerini Wix’in sipariş yönetimi araçlarından yapın.

### Önizlemeyi onayladıktan sonra metni değiştirirsem ne olur?

Yeni metin veya hedef için tekrar önizleme alın. Onay özeti incelediğiniz değişikliğe özeldir. Uygulama sırasında yeni önizlemenin özetini kullanın.

### Bir görseli içe aktarmak onu sayfaya yerleştirir mi?

Onaylı görsel aktarımı dosyayı Wix Media Manager’a ekler. Görseli orada kontrol edin, ardından uygun Wix iş akışıyla hedef sayfada veya içerikte kullanın.

### Yayının ziyaretçilere ulaştığını nasıl kontrol ederim?

Yayın işlemi sonuçlandıktan sonra herkese açık sayfa adresini açıp değişen içeriği kontrol edin. Onayladığınız içerikle ziyaretçilerin gördüğünü bu adres üzerinden karşılaştırın.
