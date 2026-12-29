# GDP ile Unreal Engine

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/epic-games/unreal-engine  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/epic-games/unreal-engine](../../en/integrations/gdp-with-epic-games-unreal-engine.md)  
> **MCP `doc_id`:** `gdp-with-epic-games-unreal-engine` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Unreal Engine 5 projenizde GDP Desktop ile seviyeleri ve aktörleri inceleyin, editör tanılarını okuyun ve desteklenen varlık iş akışlarını kullanın.

---

**Yerel editör** — Unreal Engine 5 projenizde GDP Desktop ile seviyeleri ve aktörleri inceleyin, editör tanılarını okuyun ve desteklenen varlık iş akışlarını kullanın.

## Teknik Bağlantı Özeti

- **Yön:** GDP Desktop → yerel Unreal Engine
- **Kanal:** `Local Application Bridge`
- **Kimlik Doğrulama:** Onaylı GDP cihazı ve çalışma alanı
- **Yerel Yetki:** Editör erişimi ve GDP Desktop politikası
- **Anahtar GDP Araçları:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`

## Nasıl Çalışır?

### 1. Unreal kurulumunu bulun

Seçili cihazda editörü keşfedin ve hedef .uproject dosyasını doğrulayın.

### 2. Seviyeleri ve aktörleri inceleyin

Yetkili editörde açık seviyeyi ve aktör listesini inceleyin.

### 3. Varlık aktarımını inceleyin

Onaylı bir kaynak dosya seçin ve içe aktarma sonrası varlığın hedefini doğrulayın.

### 4. Editör sonuçlarını doğrulayın

Editör grafik desteği sunuyorsa sahne ayrıntılarını veya görünüm görüntüsünü kontrol edin.

## Adım Adım Kurulum

### 1. Onaylı projeyi açın

.uproject dosyasının bulunduğu çalışma alanını açın. Unreal Engine 5’i kurun ve hedef projede Python Editor Script Plugin’i etkinleştirin.

### 2. Editörü keşfedin

GDP Desktop’ta doğru cihazı ve projeyi hedefleyin. Oturum açmadan önce kurulumu ve kullanılabilir işlemleri kontrol edin.

```text
inspect_local_app(app="unreal", operation="discover")
```

### 3. Hedef seviyeyi açın

Onaylı editör erişimiyle seviyeyi inceleyin. Varlık değiştirme ve editör betiği çalıştırma adımlarına bundan sonra geçin.

## Örnek Başlangıç İstemleri

- **Unreal projesini doğrula:** "Bu GDP cihazında Unreal’ı keşfet. Onaylı çalışma alanındaki .uproject dosyasını belirle ve başlamadan önce editör ya da eklenti gereksinimlerini bildir."
- **Açık seviyeyi incele:** "Onaylı editör oturumunda açık Unreal seviyesini incele ve aktörlerle tanıları özetle. Varlıkları kaydetme veya değiştirme."

## Araçlar Arası Devir (Handoff) Senaryoları

### Unreal Engine için Blender’da varlık hazırlayın
- **Akış:** Blender varlığı → Onaylı dışa aktarma → Editörde inceleyin
- İncelenmiş FBX varlığını onaylı çalışma alanına aktarın ve hedef projedeki içe aktarma sonucunu kontrol edin.

### Proje değişikliklerini GitHub’da inceleyin
- **Akış:** Editör değişikliği → Değişiklikleri inceleyin → Onaylı Git yayını
- Onaylanan kaynak dosyalarını ve ayarları yayımlamadan önce Unreal Engine projesindeki değişiklikleri GDP’de inceleyin.

## Yerel Güvenlik ve Yetki Sınırları

- Python köprüsü Unreal Editor’da çalışır. İşlemler kurulu editöre, proje ayarlarına ve yerel GDP politikasına bağlıdır.

> GDP bağımsız bir entegrasyondur. Unreal Engine, Epic Games, Inc. şirketinin ticari veya tescilli ticari markasıdır.

## Sıkça Sorulan Sorular

Unreal Editor proje ve seviye iş akışları.

### Hangi proje yolunu seçmeliyim?

Hedef .uproject dosyasını içeren onaylı çalışma alanını seçin. Birden fazla proje varsa doğru hedefi doğrulayın.

### Bu özellik paketlenmiş Unreal oyununda çalışır mı?

Entegrasyon editörün Python ortamını kullanır. Bu iş akışlarını Unreal Editor üzerinden yürütün.

### Python eklentisi etkin. Köprü neden hâlâ başlatılamıyor?

Eklentiyi açtığınız projenin içinde kontrol edin. Unreal Editor yeniden başlatma isterse editörü kapatıp açın. Keşif başarılı ama oturum açılmıyorsa aynı .uproject dosyasını açıp editör günlüğünü inceleyin.

### Başsız Unreal oturumundan görünüm görüntüsü alabilir miyim?

-nullrhi ile açılan oturum görünümün PNG görüntüsünü oluşturamaz. Görüntü için grafik arayüzlü editör oturumu açın. Aktörlerin metin özeti için salt okunur seviye incelemesini kullanın.

### İçe aktarılan varlık nereye gider?

Onaylı çalışma alanındaki kaynak dosyayı ve projenin Content Browser hedefini kontrol edin. Unreal, proje içeriğinin kökünü /Game olarak gösterir. Aktarım sonrasında dönen varlık yolunu bu klasörde doğrulayın.

### Açık seviyede nelerin bulunduğunu nasıl doğrularım?

Salt okunur sahne incelemesi çalıştırın ve aktör listesini kullanmadan önce bildirilen seviyeyi kontrol edin. Görsel bağlam gerekiyorsa aynı grafik oturumunda görünüm görüntüsü alın.

### Yönetilen Unreal oturumunu durdurmadan önce ne yapmalıyım?

Seviyede ve varlıklarda kaydedilmemiş değişiklikler olup olmadığına bakın. Saklamak istediklerinizi kaydedin. Yönetilen oturumu durdurmak editörü kapatabilir ve kaydedilmemiş çalışmayı kesintiye uğratabilir.

### Aktarılan bir varlığın kullanılabilir olduğunu nasıl doğrularım?

Dönen varlığı hedef projenin Content Browser’ında açın. Varlığı bir seviyeye yerleştirmeden önce içe aktarma uyarılarını, varlık türünü ve gerekli malzemelerin ya da bağlı kaynakların bulunduğunu kontrol edin.
