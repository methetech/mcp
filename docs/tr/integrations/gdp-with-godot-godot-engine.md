# GDP ile Godot Engine

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/godot/godot-engine  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/godot/godot-engine](../../en/integrations/gdp-with-godot-godot-engine.md)  
> **MCP `doc_id`:** `gdp-with-godot-godot-engine` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

GDP Desktop’ı Godot 4 projenize bağlayın. Sahne ağaçlarını ve kaynakları inceleyin, içe aktarmaları kontrol edin ve yapılandırılmış hedefe çıktı alın.

---

**Yerel editör** — GDP Desktop’ı Godot 4 projenize bağlayın. Sahne ağaçlarını ve kaynakları inceleyin, içe aktarmaları kontrol edin ve yapılandırılmış hedefe çıktı alın.

## Teknik Bağlantı Özeti

- **Yön:** GDP Desktop → yerel Godot Engine
- **Kanal:** `Local Application Bridge`
- **Kimlik Doğrulama:** Onaylı GDP cihazı ve çalışma alanı
- **Yerel Yetki:** Editör erişimi ve GDP Desktop politikası
- **Anahtar GDP Araçları:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`

## Nasıl Çalışır?

### 1. Projeyi doğrulayın

Seçili GDP cihazında editör kurulumunu project.godot ile eşleştirin.

### 2. Sahne ağaçlarını okuyun

Onaylı sahnedeki düğümleri, kaynakları ve tanıları inceleyin.

### 3. İçe aktarılan varlıkları kontrol edin

Hedef kaynağın onaylı projeye aktarıldığını ve yüklenebildiğini doğrulayın.

### 4. Proje ön ayarıyla dışa aktarın

Onaylı dışa aktarmayı istemeden önce ön ayarın ve şablonların bulunduğunu doğrulayın.

## Adım Adım Kurulum

### 1. Onaylı projeyi açın

project.godot dosyasının bulunduğu çalışma alanını açın ve eşleşen Godot 4 editörünü kurun.

### 2. Editörü keşfedin

GDP Desktop’ta doğru cihazı ve projeyi hedefleyin. Oturum açmadan önce kurulumu ve kullanılabilir işlemleri kontrol edin.

```text
inspect_local_app(app="godot", operation="discover")
```

### 3. Çıktı almadan önce inceleyin

Hedef sahneyi inceleyin. Dışa aktarmadan önce proje ön ayarını, dışa aktarma şablonlarını ve hedef konumu doğrulayın.

## Örnek Başlangıç İstemleri

- **Godot’u bul ve projeyi kontrol et:** "Bu GDP cihazında Godot’u keşfet. Editör sürümünü ve projenin incelenebilir olup olmadığını bildir. Projeyi değiştirme."
- **Godot sahnesini incele:** "Seçili Godot sahnesini incele. Düğümleri, kaynakları ve varsa içe aktarma sorunlarını özetle. Dosya yazma veya dışa aktarma yapma."

## Araçlar Arası Devir (Handoff) Senaryoları

### Godot için Blender’da varlık hazırlayın
- **Akış:** Blender varlığı → Onaylı dışa aktarma → Editörde inceleyin
- İncelenmiş glTF varlığını onaylı çalışma alanına aktarın ve hedef projedeki içe aktarma sonucunu kontrol edin.

### Proje değişikliklerini GitHub’da inceleyin
- **Akış:** Editör değişikliği → Değişiklikleri inceleyin → Onaylı Git yayını
- Onaylanan kaynak dosyalarını ve ayarları yayımlamadan önce Godot projesindeki değişiklikleri GDP’de inceleyin.

## Yerel Güvenlik ve Yetki Sınırları

- Çıktı hedefleri proje ön ayarına ve kurulu Godot şablonlarına bağlıdır. Dosya yazımı ve dışa aktarma için yerel onaylar geçerlidir.

> Me the Tech, Godot adını ve logolarını Godot Foundation tarafından verilen izinli lisans kapsamında kullanır. GDP bağımsız bir entegrasyondur.

## Sıkça Sorulan Sorular

Godot editöründe inceleme ve proje çıktısı alma.

### Godot çıktısı almak için ne gerekiyor?

Proje dışa aktarma ön ayarını yapılandırın, eşleşen şablonları kurun ve hedef konumu onaylayın.

### Çıktı almadan sahneyi inceleyebilir miyim?

Evet. Sahne düğümlerini, kaynaklarını ve tanı bilgilerini görmek için desteklenen salt okunur incelemeyle başlayın.

### Belirli bir Godot sahnesini nasıl hedeflerim?

Onaylı projedeki hedef sahnenin yolunu verin ve sonuçta bildirilen sahneyi kontrol edin. Menü, test ve oyun sahneleri ayrı olduğunda bu kontrol doğru sahnede çalışmanızı sağlar.

### İçe aktarma önbelleğinin henüz hazır olmaması ne demek?

Godot’nun içe aktarılan kaynakları yükleyebilmek için varlıkları önce işlemesi gerekebilir. Projeyi eşleşen editörde açıp içe aktarmanın bitmesini bekleyin, ardından aynı kaynağı tekrar inceleyin.

### Sahnede GDScript sözdizimi hatası çıkarsa nereye bakmalıyım?

Projeyi Godot’da açıp tanıda belirtilen dosya ve satıra gidin. Betiği inceleyip hatayı düzeltin, ardından sahnenin yüklenebildiğini tekrar kontrol edin.

### Çıktı almak istediğim platform neden görünmüyor?

Project → Export menüsünde o platforma ait ön ayarı ve onaylı projede export_presets.cfg dosyasını kontrol edin. Kurulu dışa aktarma şablonlarının Godot sürümünüzle eşleştiğini doğrulayın.

### İçe aktarılan varlığın yolundaki res:// ne anlama geliyor?

Etkin Godot projesinin kök dizinini ifade eder. Yolu Godot’nun FileSystem panelinde açın ve seçtiğiniz projedeki doğru dosyayı gösterdiğini doğrulayın.

### Tamamlanan Godot çıktısını nasıl doğrularım?

Dışa aktarma sonucunu kontrol edin ve çıktının bulunduğu konumu açın. Ön ayarı ve beklenen dosyaları doğrulayın. Uygun test ortamınız varsa çıktıyı hedef platformda çalıştırın.
