# Bilgi ve Erişim Sistemleri

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/bilgi-veri-sistemleri/bilgi-ve-erisim-sistemleri/  
> **İngilizce Sürüm:** [https://methe.tech/services/knowledge-data/knowledge-retrieval/](../../en/services/service-knowledge-retrieval.md)  
> **MCP `doc_id`:** `service-knowledge-retrieval` · **Koleksiyon:** `services` · **Güncelleme:** 2026-12-28

Uygulamaları ve yapay zeka iş akışlarını, kaynağı ve güncelliği izlenebilen onaylı bilgiyle buluşturan erişim sistemleri.

---

Uygulamaları ve yapay zeka iş akışlarını, kaynağı ve güncelliği izlenebilen onaylı bilgiyle buluşturan erişim sistemleri.

## Bu hizmet ne için

Sistemin değişen, kuruma ait veya kaynağı gösterilmesi gereken bilgiye ihtiyacı olduğunda bilgi erişimi önem kazanır. Veri alma, indeksleme, izin, arama, sıralama, kaynak gösterme ve güncelleme davranışını gerçek bilgi kümesine göre tasarlıyorum.

## Neler geliştirebilirim

- RAG ve bilgi erişimi destekli uygulamalar
- anlamsal ve hibrit arama
- doküman alma ve indeksleme
- parçalama ve metadata stratejisi
- kaynak kökeni ve atıf
- izin farkındalığı olan erişim
- güncellik ve yeniden indeksleme akışları
- erişim kalitesi değerlendirmesi

## Nasıl çalışıyorum

- Sistemin cevaplaması gereken sorular ve bu cevapları desteklemesine izin verilen kaynaklarla başlarım.
- Bilgi erişimi kalitesini model üretim kalitesinden ayrı ölçerim.
- Kullanıcının cevabı doğrulaması gerekiyorsa kaynak kimliğini akış boyunca korurum.
- Silme, izin değişikliği ve eski içerik yönetimini yaşam döngüsü gereksinimi olarak tasarlarım.

## Ne teslim ediyorum

- bilgi kaynağı envanteri
- veri alma ve indeksleme hattı
- arama ve sıralama uygulaması
- kaynak kökeni modeli
- değerlendirme sorguları
- güncelleme ve işletim planı

## Başarı nasıl ölçülür

- temsil edici sorgularda erişim precision ve recall değerleri
- kaynak kökeni kapsamı
- kaynak güncellemelerine göre güncellik
- izin doğruluğu
- cevabı destekleyen kaynak bulma oranı

## Sınırlar

RAG doğru çıktıyı garanti etmez. Kaynak kapsamı, erişim kalitesi, izinler, sıralama ve model üretimi yine değerlendirilmelidir.

## İlgili hizmetler

- [Kurumsal Bağlam Mühendisliği](https://methe.tech/hizmetler/bilgi-veri-sistemleri/baglam-muhendisligi/)
- [Doküman ve Dil Zekâsı](https://methe.tech/hizmetler/bilgi-veri-sistemleri/dokuman-ve-dil-zekasi/)
- [Yapay Zeka Güvenilirliği ve Değerlendirme Mühendisliği](https://methe.tech/hizmetler/yapay-zeka-operasyonlari-kontrol/yapay-zeka-guvenilirligi-ve-degerlendirme/)

## Başlangıç

İlk adım iş akışını, mevcut sistemi, kısıtları ve kabul kriterlerini netleştirmektir. Doğru hizmet sınırı henüz belli değilse [Yapay Zeka ve Otonom Sistemlere Hazırlık](https://methe.tech/hizmetler/buradan-baslayin/) çalışmasıyla başlanabilir.

## Çalışma ve teslimat kapsamı

- Uygunluk: available_now — Kapsamı belirlenen çalışmalar için açık; talep, kabul değildir.
- Teslimat: standard — Standart proje kapsamı; GDP zorunlu değildir.
- Hizmet düzeyi: flagship
- Çalışma aşamaları: build, connect, prove, optimize
Bu etiketler kurulu yazılım veya kesin ticari taahhüt değildir. Kabul, izinler ve teslimatlar yazılı kapsamla belirlenir.

## Sıkça Sorulan Sorular

Hibrit BM25 + vektör RAG mimarisi, yalnızca vektör veritabanı sınırları, kaynak yoksa yanıt vermeme kuralı ve erişim yetkileri hakkında sorular.

### Sadece vektör aramasına dayalı basit RAG kurulumları kurumsal belgelerde neden sıkça yetersiz kalır?

Salt vektör benzerliği ürün kodlarını, madde numaralarını, kesin terimleri ve güncel revizyonları kolayca kaçırabilir. Canlı Bilgi ve Erişim Sistemleri; kelime bazlı arama (BM25), anlamsal vektörler, meta veri filtreleme ve yeniden sıralamayı birlikte kullanır.

### Hibrit BM25 + vektör ve yeniden sıralama (rerank) yapısı yalnızca Pinecone benzeri salt vektör aramasına göre neden daha isabetlidir?

Salt vektör araması genel anlamı yakalar ama kesin parça kodlarında, mevzuat maddelerinde ve nadir teknik terimlerde ıskalayabilir. Kelime bazlı BM25 eşleşmesini vektör araması, meta veri filtreleri ve rerank katmanıyla birleştirmek gerçek kurumsal belgelerde isabeti belirgin biçimde yükseltir.

### Kaynak belgeler güncellendiğinde dizinlerin bayat kalmasını nasıl önlüyorsunuz?

Belge özetleri, sürüm meta verileri ve güncelleme/silme tetikleyicilerine bağlı artımlı indeksleme hatları kuruyoruz; böylece yürürlükten kalkmış belgeler yanıtlara karışmaz.

### Bilgi tabanında bir soruyu yanıtlayacak yeterli kanıt bulunmadığında sistem ne yapar?

Arama hattında minimum ilgililik eşikleri ve açık çekimser kalma kuralları uygulanır; ilgisiz parçalardan yanıt uydurmak yerine doğrulanmış kaynak bulunamadığı net biçimde bildirilir.

### Üretilen yanıtlar her zaman tam kaynak belgeye ve bölüme bağlanabilir mi?

Bulunduğunda kaynak kimliği, sürüm ve ilgili bölüm veya pasaj bilgisini koruyun. Atıf çözümleme, güncellik ve erişim kontrolünü test edin; kanıt yok veya eksikse yanıt atıf uydurmak yerine belirsizliği belirtmelidir.

### Departman veya müşteri bazlı belge yetkileri arama sırasında nasıl korunur?

Erişim yetki listeleri belge meta verisiyle birlikte dizinlenir ve herhangi bir parça modele ulaşmadan önce sorgu katmanında kesin olarak filtrelenir.
