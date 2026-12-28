# Yetki, Onay ve Çalıştırma Kontrolleri

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/yetki-onay-ve-calistirma-kontrolleri/  
> **İngilizce Sürüm:** [https://methe.tech/services/ai-operations-control/authority-approval-execution-controls/](../../en/services/service-authority-approval-execution-controls.md)  
> **MCP `doc_id`:** `service-authority-approval-execution-controls` · **Koleksiyon:** `services` · **Güncelleme:** 2026-12-28

Bir yapay zeka sisteminin ne zaman eyleme geçebileceğini, hangi kapsamı kullanabileceğini, yetkinin ne zaman sona ereceğini ve belirsiz etkilerin nasıl yönetileceğini tanımlayın.

---

Bir yapay zeka sisteminin ne zaman eyleme geçebileceğini, hangi kapsamı kullanabileceğini, yetkinin ne zaman sona ereceğini ve belirsiz etkilerin nasıl yönetileceğini tanımlayın.

## Bu hizmet ne için

Araç erişimi, belirli bir görevde o aracı kullanma izniyle aynı şey değildir. Bu hizmet yetenek ile sonuç arasındaki çalıştırma sınırını; kapsamı sınırlı yetki, onay, eski durum kontrolü, politika kararı ve belirsiz sonuç yönetimiyle uygular.

Controlled Autonomy ilkesi burada çalıştırılabilir hale gelir: yetenek, talep, yetki, çalıştırma ve kanıt ayrı durumlar olarak kalır.

## Neler geliştirebilirim

- kapsamı sınırlı operasyon yetkisi
- onay ve inceleme eşikleri
- okuma ve yazma ayrımı
- süre sonu ve eski yetki kontrolleri
- yüksek etkili eylem sınırları
- belirsiz etki yönetimi
- tekrar deneme ve çift etki kontrolleri
- eskalasyon ve acil durdurma kalıpları

## Nasıl çalışıyorum

- Model güveninden değil eylemin sonucundan başlarım.
- Mümkün olduğunda yetkiyi operasyon, hedef, zaman ve politikaya özel tanımlarım.
- Çalıştırma etkisi bilinmiyorsa ve tekrar deneme zararı çoğaltabilecekse fail-closed davranırım.
- Onay ve etki kanıtını isteğin kendisinden ayrı tutarım.

## Ne teslim ediyorum

- yetki modeli
- onay matrisi
- çalıştırma kontrolü uygulaması
- tekrar deneme ve belirsizlik kuralları
- denetlenebilir kanıt olayları
- operatör rehberi

## Başarı nasıl ölçülür

- politika tarafından engellenen yetkisiz eylemler
- süresi geçmiş yetkinin reddedilmesi
- belirsiz etkilerin kör tekrar yerine eskale edilmesi
- yinelenen etkinin engellenmesi
- onay ve etki izlenebilirliği

## Sınırlar

Bu hizmet penetrasyon testi, red team, SOC veya genel siber güvenlik danışmanlığı değildir. Geliştirilen sistemlerin içindeki çalıştırma güvenliği ve operasyonel yetkiyi ele alır.

## İlgili hizmetler

- [AgentOps ve Yapay Zeka Kontrol Düzlemi](https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/agentops-ve-yapay-zeka-kontrol-duzlemi/)
- [Yapay Zeka İzlenebilirliği ve Teknik Yönetişim](https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/yapay-zeka-izlenebilirligi-ve-teknik-yonetisim/)
- [İnsan ve Ajan İşletim Modeli Mühendisliği](https://methe.tech/hizmetler/otonom-sistemler/insan-ve-ajan-isletim-modeli-muhendisligi/)

## Başlangıç

İlk adım iş akışını, mevcut sistemi, kısıtları ve kabul kriterlerini netleştirmektir. Doğru hizmet sınırı henüz belli değilse [Yapay Zeka ve Otonom Sistemlere Hazırlık](https://methe.tech/hizmetler/buradan-baslayin/) çalışmasıyla başlanabilir.

## Çalışma ve teslimat kapsamı

- Uygunluk: available_now — Kapsamı belirlenen çalışmalar için açık; talep, kabul değildir.
- Teslimat: gdp_backed_available — Uygun kapsamda GDP destekli teslimat mümkün.
- Hizmet düzeyi: flagship
- Çalışma aşamaları: connect, operate, prove
- Ürün varlıkları (kapsama bağlı): GDP
Bu etiketler kurulu yazılım veya kesin ticari taahhüt değildir. Kabul, izinler ve teslimatlar yazılı kapsamla belirlenir.

## Sıkça Sorulan Sorular

En az yetki ilkesi, deterministik yetki kontrolleri vs sınıflandırıcı filtreler, onay yorgunluğu ve prompt enjeksiyonu savunması hakkında sorular.

### Yapay zeka güvenliği için sistem promptuna kural yazmak neden yeterli değildir?

Prompt kuralları tavsiye niteliğindedir ve prompt enjeksiyonuna ya da model hatasına açıktır. Gerçek güvenlik modelin dışında uygulanır: tip-güvenli araç sınırları, kapsamlı kimlik bilgileri, deterministik politika kontrolleri ve yan etki öncesi açık onay kapıları.

### Deterministik yürütme kontrolleri Llama Guard veya prompt filtreleri gibi sınıflandırıcılardan nasıl ayrılır?

Sınıflandırıcı filtreler içerik denetiminde faydalıdır ancak olasılıksal yapıları nedeniyle saldırgan girdilerle aşılabilir. Deterministik yürütme kontrolleri izin listelerini, şema sınırlarını ve insan onayını modelin dışında kesin olarak uygular.

### Farklı risk düzeyleri için kademeli onay politikalarını nasıl kuruyorsunuz?

Yetenek, talep, yetki, yürütme ve kanıtı ayırın. Okuma, taslak ve değişiklik etkin politikaya tabidir; gerektiğinde onay kesin hedef ve parametrelere bağlanır. Bazı sınırlı işlemler önceden yetkili olabilir; katalog kaydı yetki değildir.

### Acil iş akışlarını kilitlemeden ve onay yorgunluğu yaratmadan insan onayını nasıl yönetiyorsunuz?

Onay eşiklerini geri alınabilirlik, etki ve politikaya göre belirleyin; süre sonu, reddedilen veya kullanılamayan durumları tanımlayın. İşlem öncesi ilgili hedef ve etkiyi gösterin; süresi biten veya eksik onayı sessizce izne dönüştürmeyin.

### Güvenilmeyen e-posta, web sayfası veya belgeleri okuyan ajanları nasıl koruyorsunuz?

Dış içeriği talimat veya yetki değil veri olarak ele alın. Sınırlı araç parametrelerini ve dış hedefleri model dışında doğrulayın; enjeksiyon, ifşa ve reddedilen yazma senaryolarını test edin. Kontroller riski azaltır, siber güvenlik sertifikası değildir.

### Bu kontroller mevcut kimlik sağlayıcımız ve rol (RBAC) yapımızla entegre olur mu?

Evet. Ajanlara ortak bir yönetici anahtarı vermek yerine çalıştırma yetkilerini doğrudan kullanıcı kimliğine ve en az yetki rollerine bağlıyoruz.
