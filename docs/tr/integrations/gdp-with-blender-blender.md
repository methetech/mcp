# GDP ile Blender

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/blender/blender  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/blender/blender](../../en/integrations/gdp-with-blender-blender.md)  
> **MCP `doc_id`:** `gdp-with-blender-blender` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Bağlı GDP cihazında Blender’ı açın, sahneyi inceleyin ve görüntü alanını kaydedin. Yerel betik ve dışa aktarma isteklerini tam çalışma alanı ve çıktı yolu üzerinden gözden geçirin.

---

**Yerel sahne inceleme ve varlık dışa aktarma** — Bağlı GDP cihazında Blender’ı açın, sahneyi inceleyin ve görüntü alanını kaydedin. Yerel betik ve dışa aktarma isteklerini tam çalışma alanı ve çıktı yolu üzerinden gözden geçirin.

## Teknik Bağlantı Özeti

- **Yön:** GDP Node → yerel Blender
- **Kanal:** `Local Application Bridge`
- **Kimlik Doğrulama:** Onaylı GDP cihazı ve depo
- **Yerel Yetki:** Yerel uygulama izinleri ve çalışma alanı yol kontrolleri
- **Anahtar GDP Araçları:** `inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script`
- **Blender’ı indirin:** https://www.blender.org/download/ (Desteklenen bir yerel kurulum ve bağlı GDP cihazı gerekir.)

## Nasıl Çalışır?

### 1. Sahneyi inceleyin

Seçili Blender oturumundan sahnenin durumunu ve nesne hiyerarşisini okuyun.

### 2. Görsel kanıt alın

Değişiklikleri kaydetmeden önce görüntü alanını alın ve beklenen durumla karşılaştırın.

### 3. Varlık dışa aktarmayı inceleyin

Çıktı yolunu ve dışa aktarma profilini seçin. İstenen çıktıyı gözden geçirmek için deneme kontrollerini kullanın.

### 4. Yazılan çıktıyı doğrulayın

Bildirilen dışa aktarma sonucunu ve çıktı dosyalarını onaylı çalışma alanında kontrol edin.

## Adım Adım Kurulum

### 1. 1. Blender kurulumunu bulun

Hedef cihazdaki desteklenen Blender kurulumunu GDP ile bulun ve politika durumunu kontrol edin.

### 2. 2. Çalışma alanını ve sahneyi seçin

Onaylı depoyu ve tam .blend yolunu seçin. Dosyayı yetkili uygulama oturumunda açın.

### 3. 3. Salt okunur bir görüntü alın

Doğru sahneyi açtığınızı kontrol etmek için sahne hiyerarşisini okuyun ve görüntü alanının PNG kaydını alın.

## Örnek Başlangıç İstemleri

- **Sahneyi incele:** "[depo] için yetkili Blender oturumunda [sahne] dosyasını incele ve görüntü alanını PNG olarak kaydet. Ana nesneleri bildir. Düzenleme yapma."
- **Dışa aktarmayı incele:** "[sahne] dosyasından [depo içi yol] hedefine [profil] ile dışa aktarmayı deneme modunda çalıştır. Varlığı yazmadan önce hedefi, uyarıları ve kontrolleri göster."

## Araçlar Arası Devir (Handoff) Senaryoları

### İncelenen varlık değişikliklerini yayımlayın
- **Akış:** Blender çıktısı → Onaylı depo → GitHub
- Önce sahneyi ve dışa aktarılan dosyaları inceleyin. Gerekirse Git yayını için tam dosya yollarını seçin.

### Varlığı kullanan projeyi inceleyin
- **Akış:** Blender görüntüsü → GDP kontrol noktası → Codex
- Sonraki kod incelemesinin doğru varlıkları kullanabilmesi için doğrulanan çıktı yollarını ve bulguları kaydedin.

## Yerel Güvenlik ve Yetki Sınırları

- Blender bağlı GDP cihazında çalışır. Sahne düzenleme, betik ve kaydetme işlemleri cihazın yerel uygulama politikasına ve çalışma alanı sınırlarına uyar.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Blender Foundation ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

Blender sahneleri, görüntü alanı kanıtı ve yerel varlık dosyaları.

### Sahne GDP cihazımda mı açılır?

Evet. GDP, seçili cihazda çalışan desteklenen Blender kurulumuna bağlanır.

### Düzenlemeden önce sahneyi kontrol edebilir miyim?

Önce sahne incelemesi ve görüntü alanı PNG’siyle hiyerarşiyi ve görünür durumu doğrulayın.

### Dosya yazmadan dışa aktarmayı önizleyebilir miyim?

Hedef yol ve profille deneme modunu kullanın. Dışa aktarmayı istemeden önce dosya bildirimini ve uyarıları inceleyin.

### Dışa aktarılan dosyalar nereye yazılır?

Onaylı çalışma alanında istekte belirtilen depo içi konuma yazılır.

### Betikten sonra görüntü alanını kaydedebilir miyim?

Yetkili betik look_after ile hemen bir görüntü alanı PNG’si isteyebilir. Kaydetmeden veya yayımlamadan önce görüntüyü ve çalışma alanı değişikliklerini kontrol edin.
