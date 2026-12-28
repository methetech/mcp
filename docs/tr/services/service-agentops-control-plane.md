# AgentOps ve Yapay Zeka Kontrol Düzlemi

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/agentops-ve-yapay-zeka-kontrol-duzlemi/  
> **İngilizce Sürüm:** [https://methe.tech/services/ai-operations-control/agentops-control-plane/](../../en/services/service-agentops-control-plane.md)  
> **MCP `doc_id`:** `service-agentops-control-plane` · **Koleksiyon:** `services` · **Güncelleme:** 2026-12-28

Dağınık otomasyon yerine açık registry, yönlendirme, politika, kuyruk, kurtarma, kanıt ve durum kontrolleriyle ajan sistemlerini işletin.

---

Dağınık otomasyon yerine açık registry, yönlendirme, politika, kuyruk, kurtarma, kanıt ve durum kontrolleriyle ajan sistemlerini işletin.

## Bu hizmet ne için

Ajan işi modellere, araçlara, makinelere ve iş akışlarına yayıldıkça işletim problemi tek bir ajandan daha büyük hale gelir. Bu hizmet aktif işi, sahipliği, politikayı, kurtarmayı ve kanıtı görünür ve yönetilebilir yapan kontrol katmanını kurar.

## Neler geliştirebilirim

- ajan ve yetenek registry'si
- iş yönlendirme ve kuyruklama
- politika ve yetki sınırları
- operasyon durumu ve yaşam döngüsü
- kurtarma ve tekrar deneme koordinasyonu
- kanıt ve proof yüzeyleri
- insan onayı entegrasyonu
- çok düğümlü veya çok çalışma alanlı kontrol

## Nasıl çalışıyorum

- Yetenek, istek, yetki, çalıştırma ve kanıtı ayrı durumlar olarak tutarım.
- Bekleyen, belirsiz, başarısız ve doğrulanmış sonuçları birbirinden ayırırım.
- Uzun süren iş için restart sonrası korunabilen sahiplik tasarlarım.
- Sonuç doğuran etkilerde yerel veya alan politikasını yetkili bırakırım.

## Ne teslim ediyorum

- kontrol düzlemi mimarisi
- registry ve yönlendirme modeli
- operasyon yaşam döngüsü
- politika entegrasyonu
- kurtarma davranışı
- operatör durum yüzeyleri

## Başarı nasıl ölçülür

- aktif iş görünürlüğü
- kuyruk yaşı ve takılmış iş oranı
- kurtarma başarısı
- sahipsiz operasyon sayısı
- sonuç doğuran işlerde kanıt kapsamı

## Sınırlar

Kontrol düzlemi çalıştırmayı koordine eder ve gözlemler. Karşı sistem izinlerinin, hukuki sorumluluğun, siber güvenlik kontrollerinin veya insan politika sahipliğinin yerine geçmez.

## İlgili hizmetler

- [Yapay Zeka Güvenilirliği ve Değerlendirme Mühendisliği](https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/yapay-zeka-guvenilirligi-ve-degerlendirme/)
- [Yetki, Onay ve Çalıştırma Kontrolleri](https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/yetki-onay-ve-calistirma-kontrolleri/)
- [Ajan Entegrasyonu ve Çalıştırma Altyapısı](https://methe.tech/hizmetler/altyapi-entegrasyon/ajan-entegrasyonu-ve-calistirma-altyapisi/)

## Başlangıç

İlk adım iş akışını, mevcut sistemi, kısıtları ve kabul kriterlerini netleştirmektir. Doğru hizmet sınırı henüz belli değilse [Yapay Zeka ve Otonom Sistemlere Hazırlık](https://methe.tech/hizmetler/buradan-baslayin/) çalışmasıyla başlanabilir.

## Çalışma ve teslimat kapsamı

- Uygunluk: available_now — Kapsamı belirlenen çalışmalar için açık; talep, kabul değildir.
- Teslimat: gdp_backed_available — Uygun kapsamda GDP destekli teslimat mümkün.
- Hizmet düzeyi: flagship
- Çalışma aşamaları: connect, operate, prove, optimize
- Ürün varlıkları (kapsama bağlı): GDP
Bu etiketler kurulu yazılım veya kesin ticari taahhüt değildir. Kabul, izinler ve teslimatlar yazılı kapsamla belirlenir.

## Sıkça Sorulan Sorular

Canlı ajan kontrol düzlemi, hazır LLM geçit araçlarından farkı, güvenli kapanma (fail-closed) davranışı ve acil müdahale hakkında sorular.

### AgentOps Kontrol Düzlemi nedir ve bir ekip buna ne zaman ihtiyaç duyar?

Bir kurumda birden fazla ajan, araç veya otonom akış canlıya çıktığında dağınık betikler hızla izlenemez hale gelir. AgentOps Kontrol Düzlemi; kimlik, araç yetkileri, çalışma durumu, denetim günlükleri, acil durdurma anahtarları ve sürüm yönetimini tek merkezde toplar.

### Özel bir AgentOps Kontrol Düzlemi hazır LLM gateway veya gözlemlenebilirlik SaaS araçlarından nasıl ayrılır?

Hazır LLM geçitleri model çağrılarını iyi kaydeder ancak kuruma özel yazma onaylarını, yerel düğüm kilitlerini veya iç ERP/kod deposu yetki sınırlarını yönetemez. Üretim düzeyi kontrol düzlemi telemetriyi gerçek yürütme yetkisiyle birleştirir.

### Tek kontrol düzlemi hem etkileşimli istemcileri hem arka plan ajanlarını yönetebilir mi?

Evet. Araç çağrılarını ve yetki kurallarını ortak bir geçit ve politika katmanından geçirerek hem kullanıcı destekli asistanlarda hem otonom arka plan görevlerinde tutarlı denetim sağlarsınız.

### Kontrol düzleminin kendisinde ağ kesintisi veya bağımlılık arızası olursa ajanlar ne yapar?

Yetki doğrulanamadığında politika hassasiyetli değişikliklerin kapalı kalmasını tasarlayın. Yetkili salt okunur davranış, uyarı ve kurtarma gerçek dağıtıma bağlıdır; güvenmeden önce hata yollarını test edin.

### Canlı bir kontrol düzleminde hangi acil müdahale mekanizmaları bulunur?

Olası kontroller sınırlı kuyruk, politika sıkılaştırma, işlem iptali, bütçe sınırı ve doğrulanmış kurtarmadır. Her kontrolün erişilebilirliği, kapsamı ve etkisi dağıtımda gösterilmelidir; iptal geri alma değildir.

### Bu hizmet Git Diff Patcher (GDP) ile nasıl ilişkilidir?

GDP, yazılım ve depo operasyonları için bu kontrol düzlemi disiplininin canlı kanıtıdır. Aynı kesin hedefleme, politika modları ve gözlemlenebilir kanıt mimarisini kurumsal ajan sistemlerine uyarlıyoruz.
