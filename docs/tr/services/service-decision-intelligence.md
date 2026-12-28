# Veri ve Karar Zekâsı

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/bilgi-veri-sistemleri/karar-zekasi/  
> **İngilizce Sürüm:** [https://methe.tech/services/knowledge-data/decision-intelligence/](../../en/services/service-decision-intelligence.md)  
> **MCP `doc_id`:** `service-decision-intelligence` · **Koleksiyon:** `services` · **Güncelleme:** 2026-12-28

Operasyon verisini, metrikleri, analizi ve yapay zeka destekli yorumu bir araya getirerek kararların daha açık kanıtla alınmasını sağlayın.

---

Operasyon verisini, metrikleri, analizi ve yapay zeka destekli yorumu bir araya getirerek kararların daha açık kanıtla alınmasını sağlayın.

## Bu hizmet ne için

Bu hizmet önceki Veri Analizi ve Görselleştirme yaklaşımının evrimidir. Gerçek bir karar sürecini iyileştirdiği yerde veri hatları, metrikler, analiz katmanları, panolar, anomali tespiti, tahmin ve doğal dille veri erişimi geliştiriyorum.

## Neler geliştirebilirim

- veri kaynağı entegrasyonu
- metrik ve semantik katman tasarımı
- panolar ve operasyonel raporlama
- anomali tespiti
- tahmin ve senaryo desteği
- yapay zeka destekli veri keşfi
- doğal dil sorgu arayüzleri
- veri kalitesi ve güncellik kontrolleri

## Nasıl çalışıyorum

- Panodan önce hangi kararın destekleneceğini tanımlarım.
- Metrik tanımlarını açık tutar ve kaynaklara bağlarım.
- Tahminleri geleceğin gerçeği değil, hatası ölçülebilen kestirimler olarak ele alırım.
- Sonuç doğuran kararların sorumluluğunu uygun insan veya iş sürecinde tutarım.

## Ne teslim ediyorum

- veri modeli ve veri hattı
- metrik tanımları
- pano veya analitik arayüz
- gerekiyorsa tahmin veya anomali modelleri
- kalite kontrolleri
- karar desteği dokümantasyonu

## Başarı nasıl ölçülür

- veri güncelliği
- metrik tutarlılığı
- veri kalitesi hata oranı
- tahmin kullanıldığında tahmin hatası
- karar vermeye hazır çıktıya ulaşma süresi

## Sınırlar

Karar zekâsı muhakemeyi destekler. İş sorumluluğunu modele devretmez ve bir tahminin doğru çıkacağını garanti etmez.

## İlgili hizmetler

- [Doküman ve Dil Zekâsı](https://methe.tech/hizmetler/bilgi-veri-sistemleri/dokuman-ve-dil-zekasi/)
- [Ajan Entegrasyonu ve Çalıştırma Altyapısı](https://methe.tech/hizmetler/altyapi-entegrasyon/ajan-entegrasyonu-ve-calistirma-altyapisi/)
- [Yapay Zeka Ekonomisi, FinOps ve Model Stratejisi](https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/yapay-zeka-ekonomisi-finops-ve-model-stratejisi/)

## Başlangıç

İlk adım iş akışını, mevcut sistemi, kısıtları ve kabul kriterlerini netleştirmektir. Doğru hizmet sınırı henüz belli değilse [Yapay Zeka ve Otonom Sistemlere Hazırlık](https://methe.tech/hizmetler/buradan-baslayin/) çalışmasıyla başlanabilir.

## Çalışma ve teslimat kapsamı

- Uygunluk: available_now — Kapsamı belirlenen çalışmalar için açık; talep, kabul değildir.
- Teslimat: standard — Standart proje kapsamı; GDP zorunlu değildir.
- Hizmet düzeyi: specialization
- Çalışma aşamaları: build, connect, prove, optimize
Bu etiketler kurulu yazılım veya kesin ticari taahhüt değildir. Kabul, izinler ve teslimatlar yazılı kapsamla belirlenir.

## Sıkça Sorulan Sorular

Operasyonel analitik, Power BI/Looker/Metabase uyumu, güvenli doğal dil SQL sınırları ve yalın veri altyapısı hakkında sorular.

### Veri ve Karar Zekâsı standart statik grafik panelleri kurmaktan nasıl ayrılır?

Farklı departmanlarda birbiriyle çelişen grafikler karar süreçlerini yavaşlatır. Önce metrik tanımlarını, veri modellerini ve kaynak izlenebilirliğini tek tutarlı katmanda birleştiriyoruz.

### Veri ve Karar Zekâsı Power BI, Looker veya Metabase gibi mevcut BI araçlarımızla nasıl birlikte çalışır?

Mevcut BI araçlarını çöpe atmak yerine alt katmanda mutabık veri modellerini, ortak metrik tanımlarını ve kontrollü doğal dil sorgu katmanını kuruyoruz; böylece hem paneller hem yapay zeka özetleri aynı rakamı üretir.

### Pazaryerleri, CRM, faturalandırma ve web analitiği verilerini tek yapıda birleştirebilir misiniz?

Evet. Farklı SaaS, ticaret ve veritabanı kaynaklarını sorgulanabilir, mutabık analitik tablolara toplayan temiz veri hatları kuruyoruz.

### Doğal dilden SQL üreten yapay zeka özelliklerinin hatalı tablo birleştirmesini veya yetkisiz veriyi okumasını nasıl engelliyorsunuz?

Onaylı, rol kapsamlı analitik arayüzler kullanın; sorgu yapısını, satır limitini ve hedef izinlerini model dışında doğrulayın. Analizde salt okunur görünümü tercih edin; gerçek şemada kısıtlı tabloları, birleştirmeleri ve reddedilen işlemleri test edin.

### Yapay zeka sayı uydurmadan Karar Zekâsı içinde nerede devreye girer?

Tüm sayısal hesaplamalar deterministik olarak SQL veya kod tarafında yapılır. Yapay zeka yalnızca onaylı metrik katmanı üzerinde doğal dil sorgulama, anomali açıklaması ve kaynak satırlara bağlı yönetici özetlerinde kullanılır.

### Küçük veya orta ölçekli ekipler bu yapıyı yüksek veri ambarı maliyeti olmadan işletebilir mi?

Evet. Gerçek veri hacminize uygun olarak PostgreSQL, DuckDB, BigQuery veya hafif kenar/bulut hatlarıyla gereksiz altyapı maliyeti yaratmadan yalın bir mimari kuruyoruz.
