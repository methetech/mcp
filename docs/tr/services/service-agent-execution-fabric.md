# Ajan Entegrasyonu ve Çalıştırma Altyapısı

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/altyapi-entegrasyon/ajan-entegrasyonu-ve-calistirma-altyapisi/  
> **İngilizce Sürüm:** [https://methe.tech/services/infrastructure-integration/agent-execution-fabric/](../../en/services/service-agent-execution-fabric.md)  
> **MCP `doc_id`:** `service-agent-execution-fabric` · **Güncelleme:** 2026-12-26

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
