# Ajan Entegrasyonu ve Çalıştırma Altyapısı

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/altyapi-entegrasyon/ajan-entegrasyonu-ve-calistirma-altyapisi/  
> **İngilizce Sürüm:** [https://methe.tech/services/infrastructure-integration/agent-execution-fabric/](../../en/services/service-agent-execution-fabric.md)  
> **MCP `doc_id`:** `service-agent-execution-fabric` · **Koleksiyon:** `services` · **Güncelleme:** 2026-12-28

Modellerin, ajanların, araçların, çalışma alanlarının ve sağlayıcıların kimlik, yönlendirme ve yetkiyi tek katmanda eritmeden birlikte çalışmasını sağlayan çalışma altyapısı.

---

Modellerin, ajanların, araçların, çalışma alanlarının ve sağlayıcıların kimlik, yönlendirme ve yetkiyi tek katmanda eritmeden birlikte çalışmasını sağlayan çalışma altyapısı.

## Bu hizmet ne için

Ajan sistemleri yürütme birden fazla sağlayıcıya, araca, repoya, cihaza veya ortama yayıldığında zorlaşır. Bu hizmet istek, bağlam, kimlik, sonuç ve kanıtı bu yüzeyler arasında taşıyan entegrasyon altyapısını tasarlar.

## Neler geliştirebilirim

- sağlayıcı ve çalışma zamanı entegrasyonu
- ajan ve çalışan yönlendirmesi
- çalışma alanı ve görev hedefleme
- yetenek keşfi
- istek ve sonuç taşıma
- kimlik ve ilişkilendirme sınırları
- çalıştırma durumu aktarımı
- kanıt ve durum alışverişi

## Nasıl çalışıyorum

- Bağlantıyı eylem yetkisinden ayırırım.
- Birden fazla çalışma alanında kararlı kimlik ve açık hedef seçimi kullanırım.
- Tekrar deneme ve devir boyunca ilişkilendirmeyi korurum.
- Her bileşenin sürekli çevrimiçi olduğunu varsaymak yerine kısmi bağlantı ve kurtarma için tasarım yaparım.

## Ne teslim ediyorum

- entegrasyon mimarisi
- çalışma zamanı ve yönlendirme modeli
- kimlik ve hedefleme sözleşmesi
- taşıma entegrasyonu
- kurtarma davranışı
- işletim dokümantasyonu

## Başarı nasıl ölçülür

- yönlendirme doğruluğu
- tekrar deneme ve devir boyunca ilişkilendirme devamlılığı
- istek ve sonuç taşıma başarısı
- kısmi bağlantı sonrası kurtarma başarısı
- sahipsiz çalıştırma sayısı

## Sınırlar

Çalıştırma altyapısı erişilebilirlik ve koordinasyon sağlar. Tek başına yetki vermez, karşı tarafın her zaman kullanılabilir olacağını garanti etmez ve uzak eylemin başarılı olduğunu kanıtlamaz.

## İlgili hizmetler

- [MCP, Araç ve API Entegrasyonu](https://methe.tech/hizmetler/altyapi-entegrasyon/mcp-arac-ve-api-entegrasyonu/)
- [Ajan Sistemleri Mühendisliği ve Orkestrasyon](https://methe.tech/hizmetler/otonom-sistemler/orkestrasyon/)
- [AgentOps ve Yapay Zeka Kontrol Düzlemi](https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/agentops-ve-yapay-zeka-kontrol-duzlemi/)

## Başlangıç

İlk adım iş akışını, mevcut sistemi, kısıtları ve kabul kriterlerini netleştirmektir. Doğru hizmet sınırı henüz belli değilse [Yapay Zeka ve Otonom Sistemlere Hazırlık](https://methe.tech/hizmetler/buradan-baslayin/) çalışmasıyla başlanabilir.

## Çalışma ve teslimat kapsamı

- Uygunluk: available_now — Kapsamı belirlenen çalışmalar için açık; talep, kabul değildir.
- Teslimat: gdp_backed_available — Uygun kapsamda GDP destekli teslimat mümkün.
- Hizmet düzeyi: specialization
- Çalışma aşamaları: connect, operate, prove
- Ürün varlıkları (kapsama bağlı): GDP
Bu etiketler kurulu yazılım veya kesin ticari taahhüt değildir. Kabul, izinler ve teslimatlar yazılı kapsamla belirlenir.

## Sıkça Sorulan Sorular

Çalıştırma düzlemleri, klasik kuyruklarla farkı, yarım kalan iş kurtarma, kilitleme ve hibrit bulut-yerel yürütme hakkında sorular.

### Ajan Çalıştırma Altyapısı basit bir API çağrısının çözemediği hangi sorunları çözer?

Gerçek ajan işleri uzun süren araçları, tekrar denemeleri, eşzamanlı işçileri, kapsamlı yetkileri ve sıkı zaman aşımı sınırlarını içerir. Çalıştırma altyapısı dağınık araç çağrılarını dayanıklı, gözlemlenebilir ve güvenli iş birimlerine dönüştürür.

### Ajan Çalıştırma Altyapısı AWS Lambda veya Celery gibi standart iş kuyruklarından nasıl ayrılır?

Standart kuyruklar kısa ömürlü izole işleri koşturur ancak ajan hedef kilitlemesi, etkileşimli insan onay duraklatması veya hibrit yerel-bulut yönlendirmesi sunmaz. Ajan Çalıştırma Altyapısı kalıcı kontrol noktaları, hedef kilitleri, politika kapıları ve birleşik araç telemetrisi ekler.

### Bu altyapı hem bulut işçilerini hem yerel makineleri birlikte koordine edebilir mi?

Evet. Kendi GDP mimarimizde olduğu gibi bulut yönlendirmesini ve kuyruklamayı, yerel güvenlik sınırlarını bozmadan yetkili yerel yürütme düğümleriyle hibrit biçimde kurabiliyoruz.

### Uzun süren bir araç veya işçi işlemin ortasında çökerse tamamlanan ilerleme nasıl korunur?

Sistem desteklediğinde kalıcı kontrol noktaları, işlem makbuzları ve sınırlı kilitler kullanın. Hatalı adıma dönmeden önce gerçek etkiyi doğrulayın; geri alma yalnızca tanımlı ve yetkiliyse uygulanır. Zaman aşımı veya kayıp makbuz hata kanıtı değildir.

### Eşzamanlılık çakışmalarını ve kısmi hataları nasıl yönetiyorsunuz?

İşçi sahipliğini sınırlandırın, idempotency anahtarları ve hedef kilitlerini kullanın, çift işlem, kısmi hata ve eşzamanlı yazma yollarını test edin. Yeniden deneme güvenliği hedef sözleşmesi ve mutabakata bağlıdır; belirsiz değişiklik körlemesine tekrarlanmaz.

### Çalıştırma katmanında ne tür gözlemlenebilirlik bulunur?

Her işlem kimliğine bağlı yapılandırılmış zaman çizelgesi, araç çağrı kayıtları, gecikme dökümleri, çıkış kodları ve doğrulanabilir çalıştırma kanıtları üretilir.
