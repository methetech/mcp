# GDP ile Unity Editor

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/unity/unity-editor  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/unity/unity-editor](../../en/integrations/gdp-with-unity-unity-editor.md)  
> **MCP `doc_id`:** `gdp-with-unity-unity-editor` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

GDP Desktop’ı Unity projenize bağlayın. Sahne nesnelerini ve tanıları inceleyin, editör görünümünü alın ve desteklenen derlemeleri yerel politika kapsamında çalıştırın.

---

**Yerel editör** — GDP Desktop’ı Unity projenize bağlayın. Sahne nesnelerini ve tanıları inceleyin, editör görünümünü alın ve desteklenen derlemeleri yerel politika kapsamında çalıştırın.

## Teknik Bağlantı Özeti

- **Yön:** GDP Desktop → yerel Unity Editor
- **Kanal:** `Local Application Bridge`
- **Kimlik Doğrulama:** Onaylı GDP cihazı ve çalışma alanı
- **Yerel Yetki:** Editör erişimi ve GDP Desktop politikası
- **Anahtar GDP Araçları:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`

## Nasıl Çalışır?

### 1. Editör sürümünü eşleştirin

Proje sürümüyle eşleşen Unity kurulumunu bulun.

### 2. Sahne nesnelerini inceleyin

Seçilen sahnenin hiyerarşisini ve tanı bilgilerini okuyun.

### 3. Editör görünümünü yakalayın

Editörün gösterdiğini grafik desteği olan bir oturumda doğrulayın.

### 4. Onaylı hedefi derleyin

Derleme sahnelerini ve kurulu platform desteğini kontrol edin. Ardından çıktıyı ve günlükleri inceleyin.

## Adım Adım Kurulum

### 1. Onaylı projeyi açın

Unity proje kökünü açın ve ProjectSettings/ProjectVersion.txt dosyasında belirtilen editör sürümünü kurun.

### 2. Editörü keşfedin

GDP Desktop’ta doğru cihazı ve projeyi hedefleyin. Oturum açmadan önce kurulumu ve kullanılabilir işlemleri kontrol edin.

```text
inspect_local_app(app="unity", operation="discover")
```

### 3. Önce sahneyi inceleyin

Bir derleme istemeden önce onaylı editör oturumunda sahneyi inceleyin ve derleme ayarlarını doğrulayın.

## Örnek Başlangıç İstemleri

- **Eşleşen editörü bul:** "Seçili GDP cihazında Unity’yi keşfet ve sürümün projeyle eşleşip eşleşmediğini bildir. Editör oturumu başlatma."
- **Unity sahnesini incele:** "Onaylı Unity oturumunda mevcut sahne hiyerarşisini ve tanıları oku. Sahneyi değiştirmeden eksik nesneleri veya hataları bildir."

## Araçlar Arası Devir (Handoff) Senaryoları

### Unity için Blender’da varlık hazırlayın
- **Akış:** Blender varlığı → Onaylı dışa aktarma → Editörde inceleyin
- İncelenmiş FBX varlığını onaylı çalışma alanına aktarın ve hedef projedeki içe aktarma sonucunu kontrol edin.

### Proje değişikliklerini GitHub’da inceleyin
- **Akış:** Editör değişikliği → Değişiklikleri inceleyin → Onaylı Git yayını
- Onaylanan kaynak dosyalarını ve ayarları yayımlamadan önce Unity projesindeki değişiklikleri GDP’de inceleyin.

## Yerel Güvenlik ve Yetki Sınırları

- Sahne değişiklikleri, betikler ve derlemeler ilgili yerel politikaya tabidir. Görünüm yakalama için grafik desteği gerekir.

> GDP’nin Unity Technologies veya iştirakleriyle resmî bir ortaklığı yoktur. Unity, ABD’de ve diğer ülkelerde Unity Technologies’in veya iştiraklerinin ticari ya da tescilli ticari markasıdır.

## Sıkça Sorulan Sorular

Unity’de sahne inceleme ve derleme.

### Editör sürümü farklıysa ne olur?

Çalışmaya başlamadan önce ProjectVersion.txt sürümünü kontrol edin ve eşleşen editörü keşfedin.

### Başsız oturum görünüm yakalayabilir mi?

Görünüm yakalamak için grafik destekli bir oturum kullanın ve editörün işlemi desteklediğini kontrol edin.

### GDP’nin hangi sahneyi incelediğini nasıl anlarım?

Bir işlem yapmadan önce inceleme sonucundaki proje ve sahne yollarını kontrol edin. Benzer isimli sahneler varsa .unity dosyasının çalışma alanına göre yolunu belirtin.

### Sahne açıldığı hâlde Android derlemesi neden başarısız oluyor?

Derleme tanılarını okuyun ve Unity Hub’da kullandığınız Unity sürümü için Android Build Support’un kurulu olduğunu doğrulayın. Proje için bildirilen SDK ve NDK ayarlarını da kontrol edin.

### Uzun süren derlemeyi yeniden başlatmadan nasıl takip ederim?

Eşzamansız Unity derlemesinin döndürdüğü build_id değerini saklayın. Bu kimlikle ilerlemeyi, Console kayıtlarını ve hazır olduğunda doğrulanmış çıktı özetini kontrol edin.

### İçe aktarma sonrası glTF veya GLB varlığı görünmüyorsa neyi kontrol etmeliyim?

İçe aktarma uyarılarını okuyun ve projede glTFast gibi uyumlu bir glTF içe aktarıcısı olup olmadığını kontrol edin. Unity’nin standart model içe aktarıcısını kullanacaksanız varlığı FBX olarak dışa aktarabilirsiniz.

### Sahne değişikliği ne zaman diske yazılır?

Bir editör işlemi açık sahneyi değiştirebilir. İşlem sonucunu okuyun, sahneyi Unity’de kontrol edin ve değişiklikleri sahne dosyasında saklamak istediğinizde onaylı kaydetme işlemini kullanın.

### GDP, Unity projemdeki mevcut testleri çalıştırabilir mi?

Unity test işlemi, projede Unity Test Framework paketini gerektirir. Paketi ve istediğiniz test modunu kontrol edin, ardından test sonucunu ve Console hatalarını inceleyin.
