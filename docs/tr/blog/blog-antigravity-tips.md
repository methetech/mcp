# Google Antigravity İpuçları, Performans ve Yapay Zeka Optimizasyonu

> **Canlı Kanonik Sayfa:** https://methe.tech/blogum/antigravity-ipuclari/  
> **İngilizce Sürüm:** [https://methe.tech/blog/antigravity-tips/](../../en/blog/blog-antigravity-tips.md)  
> **MCP `doc_id`:** `blog-antigravity-tips` · **Koleksiyon:** `blog` · **Güncelleme:** 2026-03-06

GPU başlatma argümanlarından settings.json optimizasyonuna, yapay zeka etkileşim sanatından çoklu model kota yönetimine kadar Antigravity'den maksimum verim almanın yolları.

---

## Giriş: Yapay Zeka Çağında Hız Sınırlarını Aşmak

Yapay zeka modelleriyle kodlama ve tasarım yaparken karşılaşılan en büyük engellerden biri, sistemin yetersiz konfigürasyonu nedeniyle yaşanan gecikmeler ve arayüz takılmalarıdır. Özellikle Google Antigravity ve benzeri gelişmiş AI kodlama asistanlarını kullanırken, donanım kaynaklarınızı doğru yönlendirmediğiniz sürece sürecin yavaşlaması kaçınılmazdır. Bu rehberde, yılların getirdiği tecrübeyle rafine edilmiş, methetech ekosisteminde de aktif olarak kullandığımız Antigravity optimizasyon sırlarını, arayüz performans hilelerini ve çoklu model planlama stratejilerini adım adım inceleyeceğiz. Amacımız, yapay zeka ile etkileşiminizi bir sohbetten çıkarıp, yüksek performanslı bir mühendislik operasyonuna dönüştürmektir.

## GPU Optimizasyonu ile Takılmalara Son

Google Antigravity gibi ağır electron/chromium tabanlı arayüzler, varsayılan ayarlarında genellikle sistemi yormamak adına muhafazakar davranır. Arayüzün yavaşlamasını engellemek ve işlemci (CPU) üzerindeki yükü hafifletmek için grafik birimini (GPU) tam kapasiteyle devreye sokmamız gerekir.

Uygulamanın başlatma argümanlarına şu komutları ekleyerek donanım ivmelendirmesini zorlayabilirsiniz:
`--disable-gpu-driver-bug-workarounds --ignore-gpu-blacklist --enable-gpu-rasterization`

Bu kodları sisteminize şu şekilde entegre edebilirsiniz:

- **Windows Kullanıcıları:** Antigravity kısayolunuza sağ tıklayıp "Özellikler" e girin. "Hedef" (Target) satırının en sonuna bir boşluk bırakarak bu argümanları yapıştırın.
- **Mac/Linux Kullanıcıları:** Terminal üzerinden uygulamayı başlatırken veya `.desktop` dosyalarındaki `Exec=` satırında bu parametreleri çalıştırılabilir dosyanın ardına ekleyin.

Bu üç parametre sırasıyla; ekran kartı sürücünüzün gereksiz 'güvenli mod' frenlerini iptal eder, ekran kartınız kara listede olsa bile donanım hızlandırmayı zorlar ve arayüz çizim yükünü (pixel painting) tamamen ekran kartına aktarır. Windows sistemlerde arayüz akıcılığını inanılmaz derecede artırdığı yaşanmış bir gerçektir.

## Arayüz Kontrolü ve Optimizasyon Ayarları

Sistemin RAM tüketimi arttığında veya ekran yırtılmaları yaşamaya başladığınızda uygulamayı tamamen kapatıp açmak yerine, geliştirici komut paletini kullanarak sistemi saniyeler içinde tazeleyebilirsiniz. `CTRL(⌘) + Shift + P` kısayolu ile paleti açıp `Developer: Reload Window` komutunu çalıştırmak, sadece RAM'i boşaltmakla kalmaz, takılı kalan donuk işlemleri de zorla sonlandırarak ekranı ilk anki akıcılığına kavuşturur.

Bunun yanında, Antigravity'nin beyni olan `settings.json` dosyası (`.gemini/` klasörü içinde bulunur) projenizin kaderini belirler. Yapay zekanın `node_modules` gibi devasa paket klasörlerini okuyup indekslemesini engellemek veya ekran kartını yoracak gereksiz görsel eklentileri kapatmak zorundasınız. Bu dosyadaki gereksiz tarama işlemlerini `false` olarak işaretlemek, token israfını ve bekleme sürelerini yarı yarıya indirecektir.

## Yapay Zeka ile Etkileşim Sanatı

Devasa bir projeyi IDE'de ilk kez açtığınızda yapay zekadan hemen mucizeler beklememelisiniz. Uygulamanın arka plan servislerinin ve language server'ların (dil sunucuları) tam olarak ayağa kalkması için açılışta yaklaşık 30 saniye tanıyın. İlk komutunuzu basit bir hazırlık mesajı (ping) olarak gönderip iletişimi test edin, asıl ağır mimari görevleri sistem stabiliteye kavuştuktan sonra verin.

Zorlu mimari kararlarda veya karmaşık kodlama işlerinde prompt'unuzun içine mutlaka `thinking_level="high"` veya `step-by-step` algoritmalarını dahil edin. Modelin seviyesini ayarlardan en yükseğe çekmek sadece onun maksimum potansiyelini belirler; bu potansiyeli %100 kullanması için ona spesifik olarak "bu konuyu derinlemesine analiz etmeden koda başlama" minvalinde net direktifler vermeniz gerekir.

Zamanla uzayan oturumlar, modelin hafızasını çöplüğe çevirir ve halüsinasyonları başlatır. Hata yapmaya başladığını hissettiğiniz an 'Bağlam Sıkıştırma' taktiğini uygulayın: Yapay zekadan o ana kadar ki ilerlemenizi teknik bir özet halinde madde madde dökmesini isteyin, ardından oturumu temizleyip sadece bu özetle yeni bir oturummuş gibi temiz bir zihinle devam edin.

## Çoklu Model Planlaması ve Operasyon Yönetimi

Yoğun bir kodlama seansına başlarken limit sendromuna girmemek için mevcut tüm modellerinizi (Gemini Pro, Flash, Opus vb.) stratejik olarak hazırlayın. Operasyonun başında her modelle ufak bir etkileşime girerek yenilenme sayaçlarını (örn. 5 saatlik kotaları) senkronize başlatın. Böylece ana modelinizin kotası dolduğunda, ikinci favori modelinizle projeye kesintisiz devam ederken ilk modelin dinlenme süresi aradan çıkmış olacaktır.

Mimari kararlar ve proje planlaması (implementation_plan.md) aşamasında kurallara harfiyen uyma konusunda son derece titiz olan analitik modelleri (örn: Opus) tercih edin. Plan kusursuz bir şekilde oluşturulduktan sonra, asıl kodlama aşamasında hız ve refleksin öne çıktığı modellere geçiş yapabilirsiniz.

Özetle strateji basittir: Hata payının sıfır olduğu kritik mimari dönüşümlerde analitik gücü en yüksek olan modelleri kullanın. Rutin kod yazımı, refactoring veya hobi amaçlı 'vibe coding' seanslarında ise hızıyla öne çıkan (ve bu hızı sayesinde ufak dikkatsizlikleri saniyeler içinde geri alıp düzeltebilen) pratik modelleri tercih edin.
