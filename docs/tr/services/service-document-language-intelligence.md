# Doküman ve Dil Zekâsı

> **Canlı Kanonik Sayfa:** https://methe.tech/hizmetler/bilgi-veri-sistemleri/dokuman-ve-dil-zekasi/  
> **İngilizce Sürüm:** [https://methe.tech/services/knowledge-data/document-language-intelligence/](../../en/services/service-document-language-intelligence.md)  
> **MCP `doc_id`:** `service-document-language-intelligence` · **Koleksiyon:** `services` · **Güncelleme:** 2026-12-28

Metin, doküman ve dil yoğun iş akışlarını aranabilir, yapılandırılmış ve incelenebilir bilgi sistemlerine dönüştürün.

---

Metin, doküman ve dil yoğun iş akışlarını aranabilir, yapılandırılmış ve incelenebilir bilgi sistemlerine dönüştürün.

## Bu hizmet ne için

Bu hizmet önceki NLP Araçları hizmetindeki yararlı yeteneklerin yeni yeridir. Çıkarım, sınıflandırma, özetleme, arama, çok dilli işleme ve doküman akışlarını; göreve en uygun deterministik ayrıştırma, istatistiksel yöntem, embedding, dil modeli ve insan incelemesi kombinasyonuyla ele alır.

## Neler geliştirebilirim

- doküman sınıflandırma
- yapılandırılmış veri çıkarımı
- özetleme ve inceleme desteği
- anlamsal arama
- çok dilli işleme
- talep, e-posta, sözleşme ve içerik akışları
- varlık ve metadata çıkarımı
- doküman işleme kalitesi değerlendirmesi

## Nasıl çalışıyorum

- Görevin ihtiyacını karşılayan en küçük tekniği seçerim.
- Yapılandırılmış çıkarımda şema ve doğrulama kullanırım.
- Belirsiz, sonuç doğuran veya hukuki açıdan hassas yorumlarda insan incelemesini korurum.
- Tek bir genel doğruluk oranı yerine doküman türüne, dile ve hata biçimine göre değerlendirme yaparım.

## Ne teslim ediyorum

- doküman iş akışı tasarımı
- işleme hattı
- şema ve çıkarım kuralları
- arama veya sınıflandırma uygulaması
- değerlendirme seti
- inceleme ve istisna akışı

## Başarı nasıl ölçülür

- çıkarım veya sınıflandırma precision ve recall değerleri
- şema geçerliliği
- insan inceleme oranı
- doküman türü ve dile göre kalite
- işleme gecikmesi

## Sınırlar

Dil modelleri yorumlamaya yardımcı olabilir, ancak sözleşme, sağlık kaydı, finansal doküman veya başka önemli materyallerin kusursuz okuyucusu gibi sunulmamalıdır.

## İlgili hizmetler

- [Bilgi ve Erişim Sistemleri](https://methe.tech/hizmetler/bilgi-veri-sistemleri/bilgi-ve-erisim-sistemleri/)
- [Kurumsal Bağlam Mühendisliği](https://methe.tech/hizmetler/bilgi-veri-sistemleri/baglam-muhendisligi/)
- [Veri ve Karar Zekâsı](https://methe.tech/hizmetler/bilgi-veri-sistemleri/karar-zekasi/)

## Başlangıç

İlk adım iş akışını, mevcut sistemi, kısıtları ve kabul kriterlerini netleştirmektir. Doğru hizmet sınırı henüz belli değilse [Yapay Zeka ve Otonom Sistemlere Hazırlık](https://methe.tech/hizmetler/buradan-baslayin/) çalışmasıyla başlanabilir.

## Çalışma ve teslimat kapsamı

- Uygunluk: available_now — Kapsamı belirlenen çalışmalar için açık; talep, kabul değildir.
- Teslimat: standard — Standart proje kapsamı; GDP zorunlu değildir.
- Hizmet düzeyi: specialization
- Çalışma aşamaları: build, connect, prove
Bu etiketler kurulu yazılım veya kesin ticari taahhüt değildir. Kabul, izinler ve teslimatlar yazılı kapsamla belirlenir.

## Sıkça Sorulan Sorular

Yapısal veri çıkarımı, şablon tabanlı OCR farkı, düşük kaliteli taramalar ve Türkçe/İngilizce belge işleme hakkında sorular.

### Hangi tür belgeler yapısal operasyon verisine dönüştürülebilir?

Faturalar, sipariş formları, sözleşmeler, teknik veri sayfaları, akademik makaleler, ürün katalogları ve müşteri yazışmaları dahil tablolu veya taranmış PDF belgeler işlenebilir.

### Yapay zeka destekli yapısal çıkarım klasik şablon tabanlı OCR araçlarından nasıl ayrılır?

Klasik şablon OCR sistemleri bir tedarikçi tablo sütununu kaydırdığında veya PDF düzenini değiştirdiğinde bozulur. Çok kipli çıkarımı katı JSON şemaları ve deterministik matematik kontrolleriyle birleştirmek yeni şablonlara uyum sağlarken kritik rakamları doğrular.

### Finansal veya sözleşme alanlarında çıkarım doğruluğunu nasıl kontrol ediyorsunuz?

Sıkı JSON şema doğrulaması, deterministik çapraz kontroller (satır toplamı kontrolü, tarih/tutar tutarlılığı, vergi numarası biçimi) ve uyuşmazlık durumunda insan inceleme kuyruğuna yönlendirme uyguluyoruz.

### Düşük çözünürlüklü taramalar, el yazısı notlar veya birleştirilmiş çok sayfalı PDF dosyaları nasıl işlenir?

Alım hattı önce sayfaları ayırıp sınıflandırır, okunabilirlik ve alan güven puanını ölçer, çapraz tutarlılık kontrollerini koşar ve okunamayan ya da çelişkili belgeleri otomatik olarak insan doğrulama kuyruğuna aktarır.

### Doküman hatları Türkçe dil yapısını ve karışık TR/EN belgeleri sorunsuz işler mi?

Evet. Türkçe ve İngilizce iş terminolojisi, karakter yapısı, sayı/tarih biçimleri ve çok dilli belge düzenleri üzerinde doğrudan test edilmiş hatlar kuruyoruz.

### Doğrulanmış çıktılar hangi sistemlere aktarılır?

Onaylanan yapısal veriler kaynak sayfa referanslarıyla birlikte temiz API bağlantıları üzerinden doğrudan ERP, veritabanı, muhasebe yazılımı veya inceleme panelinize aktarılır.
