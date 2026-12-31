# Google Antigravity İpuçları ve Performans Rehberi

> **Canlı Kanonik Sayfa:** https://methe.tech/blogum/antigravity-ipuclari/  
> **İngilizce Sürüm:** [https://methe.tech/blog/antigravity-tips/](../../en/blog/blog-antigravity-tips.md)  
> **MCP `doc_id`:** `blog-antigravity-tips` · **Koleksiyon:** `blog` · **Güncelleme:** 2026-12-30

Yavaşlayan Antigravity oturumlarını hızla ayrıştırın, okuma süresi hatasını teste kadar izleyin, doğru Gemini veya Claude modelini seçin ve kotaları yönetin.

---

## Antigravity yavaşsa önce neyi ölçmeli?

**Google Antigravity yavaşlıyor veya donuyorsa** ilk iş rastgele GPU bayraklarını kurcalamak değil; önce üç darboğazı birbirinden ayırmaktır: (1) uzun konuşma veya açık diff/tarayıcı panellerinden kaynaklanan **arayüz gecikmesi**, (2) izin veya MCP tur sürelerinden gelen **ilk yanıt/araç gecikmesi** ve (3) onay bekleyen ya da port tutan **arka plan komutları**.

Ayarları değiştirmeden önce boş bir “merhaba” yerine bağlantıyı ve dosya erişimini tek seferde sınayan somut bir mesaj gönderin:

```text
Bu yazının okuma süresi nereden geliyor?
Blog kartından ve yazının içinden başlayıp hesabı yapan
fonksiyona kadar iki yolu da izle. Aynı metin için iki
farklı sonuç çıkabilir mi? Dosyaları değiştirmeden göster.
```

İki mesaj da bağlantının çalıştığını gösterir. İkincisi ayrıca ajanın doğru projeyi görüp görmediğini, hangi dosyalara erişebildiğini ve benim kafamdaki sorunu anlayıp anlamadığını açığa çıkarır. Cevap gecikirse de artık bakabileceğim bir işlem var. İlk dosyayı açabildi mi?

Bu örneği özellikle seçtim. Bu yazının eski kaynak dosyasının başında `readTime` alanı vardı. Değerini değiştirip sayfayı yenilediğinizde ekrandaki süre aynı kalıyordu. Çünkü hem liste hem de yazı sayfası süreyi Markdown gövdesinden yeniden hesaplıyor. Ajanın bulduğu ilk sayı, değiştirmesi gereken sayı olmayabilir.

**30 Aralık 2026 güncellemesi.** İlk yayın 24 Şubat'tı. Aşağıdaki komutları kullanırken masaüstü uygulaması (App), terminal (CLI) ve editör ayrımına dikkat edin. Sürüm ve hesap farklarını [Google'ın değişiklik kaydından](https://antigravity.google/docs/changelog/) kontrol edebilirsiniz. Antigravity'yi yerel Git yama incelemesi ve çoklu MCP iş akışlarıyla kullanıyorsanız [Antigravity'yi GDP'ye bağlama](https://methe.tech/yardim/gdp/antigravity-gdp-baglantisi/) rehberine ve [GDP genel bakışına](https://mcp.methe.tech/tr/gdp) göz atabilirsiniz.

## İlk beş dakikada sorunu ayırın

“Antigravity donuyor” dediğinizde önce beklerken ne yapabildiğinizi sorarım. Aşağıdaki dört belirtiden size en yakın olanla başlayın.

- **Yazdığım harf ekrana geç düşüyor.** Ajan boşta iken kısa bir konuşmada ve uzun konuşmada aynı metni yazın. Uzun bir diff veya tarayıcı paneli açıksa kapatıp tekrar deneyin. Aynı sırada işletim sisteminden hangi işlemin CPU, bellek veya diski kullandığına bakın.
- **Mesaj gidiyor, ilk yanıt gecikiyor.** Aynı model ve düşünme düzeyiyle yeni bir konuşmada, araç gerektirmeyen kısa bir soru sorun. Ardından belirli bir yerel dosyadan tek bir bilgi isteyin. Aradaki farkı kaydedin. İkinci deneme izin, dosya erişimi ve araç süresini de içerir.
- **Ajan komuta gelince bekliyor.** Son araç çağrısını açın. Onay mı bekliyor, test mi koşuyor, yoksa sunucu bağlantı dinlemeye mi başladı? Bir geliştirme sunucusu çalıştığı sürece terminalin meşgul kalması beklenir. Hazır olduğunu yerel adrese istek göndererek sınayın.
- **Yanıt hızlı geliyor, iş bitmiyor.** Kaç kez aynı dosyaya döndüğünü ve aynı testi neden tekrarladığını sorun. İki denemeden sonra aynı hata geliyorsa üçüncü değişiklikten önce ilk varsayımı çürütecek bir deney isteyin.

### İlk yanıttan geçen teste kadar

Karşılaştırma yaparken aynı commit, aynı başlangıç dosyaları ve aynı görevi kullanın. Her denemede yalnızca bir ayarı değiştirin. İlk soğuk açılışı ayrı kaydedin. Sonra üç tekrarın ortanca süresine bakın. Benim ölçüm notum şu kadar kısa.

```text
Sürüm / işletim sistemi / model / düşünme düzeyi
Gönder → ilk görünür yanıt
Gönder → ilk başarılı araç çağrısı
Gönder → kabul testinin ilk kez geçmesi
Bekleyen onaylar / tekrarlar / elle yaptığım düzeltmeler
```

Bir model 15 saniyede yanlış dosyayı düzeltip iki tur daha istiyorsa, 40 saniyede doğru testi geçen seçenek daha erken bitirmiş olabilir. Bunlar örnek süreler. Kendi işinizde son satırı tutmazsanız, ajana harcadığınız zamanı ölçümün dışında bırakırsınız.

### GPU, RAM ve settings.json

Eski GPU başlatma bayraklarını kaldırdım. Bir sürücüye özel geçici çözümü tüm okurlara önermek için elimde tekrarlanabilir bir ölçüm yok. Editörde `Developer: Reload Window` varsa önce çalışmanızı kaydedin. Yenilemenin ardından ayrı terminal süreçlerinin durumunu ayrıca kontrol edin. Pencerenin geri gelmesi tüm alt süreçlerin kapandığını göstermez.

Sürümü de deneyin bir parçası sayın. Örneğin Google, App 2.40.1'de uzun oturumlar ve arka plan komutları sırasında diske gereğinden fazla yazma sorununu düzeltti. Benzer bir belirti görürseniz önce sürümünüzü kontrol edin. Editör ayarlarını, CLI'ın `~/.gemini/antigravity-cli/settings.json` dosyasını ve MCP yapılandırmasını birbirine karıştırmayın. [Uygulama sorun giderme](https://antigravity.google/docs/troubleshooting/) ve [CLI sorun giderme](https://antigravity.google/docs/cli/troubleshooting/) sayfaları farklı sorunlara bakıyor.

## Şubattan bu yana ne değişti?

- **Mart ve nisan.** Linux'ta terminal yalıtımı, MCP iyileştirmeleri ve ajan izinleri geldi. Eski bir eğitimde otomatik çalışan komut sizde onay bekleyebilir.
- **Mayıs ve haziran.** 19 Mayıs'ta [Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2/) ile masaüstü uygulaması, CLI ve SDK ön plana çıktı. Gemini 3.5 Flash geldi. Haziranda kota ekranı yenilendi.
- **Temmuz ve ağustos.** Gemini 3.6 ve 3.7 Flash, sıraya alınan mesajlar, MCP zaman aşımları, Remote Control, gömülü terminal ve Git araçları eklendi. Uzun konuşmaların performansı da birkaç sürümde ele alındı.
- **Eylül ve ekim.** Gemini 3.8 Flash ve ardından Gemini 4 Argon geldi. `/boost`, `/plan`, Windows terminal yalıtımı, otomasyonlar, `/compact` ve yerleşik tarayıcı bu dönemde kullanıma girdi.
- **Kasım.** Carbon, Hydrogen ve Neon ile model seçimi değişti. Remote Agents, `/swarm`, Dynamic Workflows, SSH ve MCP Apps geldi.
- **Aralık.** Yerel konuşmaları dallandırma, kişisel Gemini API anahtarı, yenilenen izinler ve 18 Aralık'ta [Gemini Helium](https://antigravity.google/blog/gemini-helium-in-google-antigravity/) geldi. 22 Aralık'ta App 2.43.0 ile Remote Agents tüm kişisel planlara açıldı ve Workspace Trust kademeli dağıtıma girdi. 24 Aralık tarihli 2.43.1, dil menüsünü düzeltti.

Bir özellik sizde görünmüyorsa ilk olarak kullandığınız ürünün sürümüne bakın. App, bağımsız IDE, editör eklentileri, CLI ve SDK'nın [sürüm geçmişleri](https://antigravity.google/docs/changelog/) ayrı.

## Hangi Antigravity ile çalışıyorsunuz?

Bir dosyayı açık tutup satır satır düzenliyorsanız editör eklentisiyle başlayın. Birkaç işi izleyip planlara yorum bırakacaksanız App daha rahat. Aynı deneyi farklı dallarda çalıştıracaksanız terminalde `agy` kullanın. Python uygulamanızın içinden araç, oturum ve çıktı biçimini yönetmek istiyorsanız [SDK'ya](https://antigravity.google/docs/sdk/overview/) bakın.

Terminalde ilk baktığım üç şey erişebildiğim modeller, kalan kullanım hakkı ve çalışma dizinindeki değişiklikler. Aşağıdaki örnek bir Git deposu için.

```bash
git status --short --branch
agy models
agy usage
```

`agy models` kabuğa yazılır. `/model` ise `agy` ile açtığınız etkileşimli oturumda çalışır. İnternetten kopyaladığınız model kimliği hata veriyorsa hesabınızdaki listeyi kullanın. [Komut özeti](https://antigravity.google/docs/cheatsheet/) hangi komutun nerede çalıştığını gösteriyor.

Gemini CLI'dan geçiyorsanız ilk açılıştaki aktarım listesini inceleyin. Eklentiler için `agy plugin import gemini`, App için `/migrate-agent-settings` seçenekleri var. Eski bir MCP sunucusunu elle eklemeden önce aktarılmış mı bakın. [Geçiş rehberi](https://antigravity.google/docs/cli/gcli-migration/)

## Modeli işin en zor kararına göre seçin

**Gemini Helium ve Hydrogen.** İkisi de tüm planlarda var. Helium ücretsiz hesaplarda, Plus'ta ve standart Pro denemelerinde varsayılan seçenek. Kuralı zaten bildiğim bir dönüşüm, küçük bir hata düzeltmesi veya birim testi için önce Helium'u denerim. Aynı görevde sık sık ek açıklama gerekiyorsa birkaç örneği Hydrogen ile de karşılaştırırım.

**Gemini Neon ve Carbon.** İki ayrı işlem aynı kaydı sahiplenebiliyorsa önce hangi sırada çalışmaları gerektiğine karar vermek gerekir. Böyle bir soruda Neon veya Carbon'a olay sırasını çizdirir, önerdiği çözümü bozacak ikinci bir sıralama isterim. Ücretli Pro, Ultra ve uygun kurumsal hesaplarda bulunurlar. Bazı cihazlarla gelen Pro denemeleri de kapsama giriyor.

**Claude Sonnet 5.5 ve Opus 5.5.** Ücretli Pro, Ultra ve uygun kurumsal kataloglarda yer alıyorlar. Standart Pro denemesinde bu erişimi varsaymayın. İkinci bir görüş alacaksam diğer modele önceki ajanın vardığı sonucu en başta vermem. Aynı hatayı, aynı dosyaları ve beklenen davranışı verip iki açıklamanın hangi testte ayrıştığına bakarım.

**Eski model adları.** Google'ın güncel tablosunda Gemini Argon, 3.8, 3.7 ve 3.6 Flash ile 3.1 Pro kurumsal sütunda. Eğitim videosunda listelenen seçenekleri kendi hesabınızda görememenizin nedeni bu olabilir. Görsel üretiminde kullanılan Nano Banana 2 ise ayrı bir araç modeli. [Güncel model ve plan tablosu](https://antigravity.google/docs/models/)

### Düşünme düzeyini nereden ayarlamalı?

Helium ve Neon'da Low, Medium, High ve Extra seçenekleri var. Varsayılan High. CLI'da Extra'nın karşılığı `xhigh`. Her iki modelin bağlam penceresi 512 bin token'a kadar çıkıyor. Ayarı model seçicisinden veya desteklenen tek model oturumunda [`/effort`](https://antigravity.google/docs/cli/commands/effort/) ile değiştirin. İsteme `thinking_level="high"` yazmak, arayüzdeki seçimi yaptığınız anlamına gelmez.

Aynı doğrulama kuralını yirmi forma uygularken düşük düzeyi deneyin. Yirmi formun hangilerinde bu kuralın yanlış olacağını araştırırken düşünme düzeyini yükseltmek daha anlamlı. Sonucu bozan ilk karşı örneği saklayın. Bir sonraki model güncellemesinde aynı deneyi tekrarlayabilirsiniz.

### Orchestrator ne zaman işe yarar?

Planı çıkaracak modelle dosyaları düzenleyecek modeli tek konuşmada eşleştirir. Uygun hesaplarda varsayılan ikili Neon ve Helium. Helium kullanılamadığında Hydrogen devreye girebilir. Planlayıcı için Opus 5.5, uygulama için Sonnet 5.5 de seçilebilir. App'te **Settings → Models → Orchestrator Settings**, CLI'da `/model` içindeki Orchestrator satırını açın. İki rolün düşünme düzeyi buradan ayrı ayrı ayarlanır. Modeli bir tur sürerken değiştirirseniz o tur önceki modelle tamamlanır. Karşılaştırmaya sonraki mesajla başlayın.

Okuma süresi örneğinde planlayıcının işi hesabın blogla Yardım arasında paylaşıldığını fark etmek. Uygulayıcının işi formülü değiştirmek ve her iki bölümde sonuçları ölçmek. Sadece bir yazım hatası için bu iş bölümünü kurmazdım.

## Kota, bağlam ve ücretlendirme

Bağlam konuşmanın o anda taşıdığı bilgiyi, kota hesabınızın belirli sürede kullanabildiği kapasiteyi gösterir. `/compact` eski konuşmayı özetler. Harcanmış kotayı geri getirmez.

- Ücretsiz ve Plus hesaplarda Google haftalık sınır belirtiyor. Standart Pro denemesinde kapasiteye bağlı daha düşük kullanım hakkı var.
- Ücretli Pro ve Ultra'da beş saatlik yenilenme ve haftalık üst sınır birlikte geçerli. Aynı gruptaki Gemini modelleri kotayı paylaşır. Her birine önceden mesaj atmak ek kapasite sağlamaz.
- App'te **Settings → Usage** veya model menüsündeki **View Usage** ekranını açın. CLI'da `/usage`, kabukta `agy usage --json` kullanın. Kurum hesabında tüketimi yönetici takip ediyor olabilir.
- Uygun bir planda krediyle aşım açıksa temel kota bitince yapay zeka kredileri harcanabilir. Uzun bir işi bırakıp gitmeden önce bu tercihi de kontrol edin.

Kişisel hesapla masaüstü App'e kendi Gemini API anahtarınızı eklediğinizde yerel Gemini istekleri ve commit mesajı üretimi API hesabınıza gider. Anahtarın kotası biterse uygulama kendiliğinden aboneliğinize dönmez. Yerelde üçüncü taraf modelleri de görünmez. Planınıza dönmek için anahtarı ayarlardan silip uygulamayı yeniden başlatın. Buluttaki Remote Agents plan kotasını kullanmaya devam eder. [Kota ve krediler](https://antigravity.google/docs/plans/) · [API anahtarı kapsamı](https://antigravity.google/docs/models/)

## Bir sorunu ajana nasıl tarif ederim?

Okuma süresine dönelim. “Süreler çok uzun, kısalt” dediğimde ajan, sonucu 0,8 ile çarparak görevi tamamlayabilir. Bu çözümün yanlış olabileceği bir metni baştan vermek, uzun bir talimat listesinden daha çok işe yarar.

```text
/plan Okuma süresini üç örnek üzerinden incele.
A. 600 kelimelik bir yazı.
B. Aynı yazı ve 60 dolu kod satırı ile altı görsel.
C. A ile aynı görünür metin, uzun URL'ler ve gizli HTML yorumları.

A ile C aynı süreyi vermeli. B daha uzun olmalı.
Blog listesi, yazı ve Yardım üzerinden çağrı yollarını bul.
Türkçe ve İngilizce sonuçları değişiklik öncesinde göster.
Şimdilik planı ve hangi durumda vazgeçeceğini yaz.
```

Bu örnekte her kelimeyi saymanın bile bir tasarım kararı olduğunu görebilirsiniz. `get_user_profile` tek bir fonksiyon adı. Alt çizgilerden ayırırsanız üç kelime olur. Bir kod bloğunda örnek olarak geçen görsel etiketini de resim sayarsanız aynı içeriği iki kez saymış olursunuz.

Önce ürün kararı gerekiyorsa `/grill-me` ile başlayın. Mesela “Okurun örneği bilgisayarında çalıştırdığı süreyi de ekleyelim mi?” sorusuna kod cevap veremez. Ama hesabı kaç sayfanın kullandığını ajan projede bulabilir. [Tasarım soruları](https://antigravity.google/docs/commands/grill-me/) · [Planı inceleme](https://antigravity.google/docs/plan/)

### Sonucu elde kontrol edin

İngilizce örnekte eski hesap dakikada 200 kelime, kod satırı başına iki saniye ve görsel başına on saniyeydi. B için üç dakika metin, iki dakika kod ve bir dakika görsel çıkıyordu. Toplam altı dakika.

Yeni tahminde dakikada 240 kelime, dolu kod satırı başına bir saniye ve görsel başına dört saniye kullanırsak sonuç 150 + 60 + 24 = 234 saniye. En yakın dakikaya yuvarlayınca **4 dakika**. Türkçe metin için seçtiğimiz 210 kelimeyle yaklaşık 255 saniye, yine 4 dakika. Bunlar site için seçtiğimiz tahminler. Bir okurun kodu kurup çalıştırmasını bu süreye katmıyoruz.

Asıl sınama C. Bir bağlantının hedef adresini uzatınca veya görünmeyen bir açıklama ekleyince süre değişiyorsa, katsayılarla oynamaya devam etmek o hatayı çözmeyecek.

## Uzun konuşmayı dosyaları kaybetmeden yönetin

Aynı konuşmada üç saat çalıştıktan sonra ajanın eski bir kararı unutması can sıkıyor. Daha sinsi bir hata, doğru hatırladığı kararın dayandığı dosyanın o sırada başka biri tarafından değiştirilmiş olması. Bu yüzden bir konuşmayı devralırken ilk iş olarak son özeti diskteki durumla karşılaştırırım.

1. **Bağlamı daraltın.** `@` ile hesaplayıcıyı ve onu çağıran iki bileşeni seçin. App'te eski bir konuşmayı da ekleyebilirsiniz. Bin satırlık derleme çıktısından önce başarısız komutu, ilk hatayı ve ilgili satırları verin.
2. **Yan soruyu ayırın.** `/btw Yardım sayfaları görsel sayısını nereden alıyor?` Ana görev sürerken yanıtı alın. Yan konuşma ana geçmişe eklenmez. Sonuç planı değiştiriyorsa kararı ana konuşmaya taşıyın.
3. **Ölçün ve özetleyin.** CLI'da [`/context`](https://antigravity.google/docs/cli/commands/context/) ile hangi dosyaların ve işlemlerin yer kapladığına bakın. Araştırma bitince `/compact` kullanın. Tek başına yazarsanız özetlemeden sonra bekler. Devamına talimat eklerseniz ajan yeni bağlamda o talimatı da yanıtlar.
4. **Geri döndüğünüzde kontrol edin.** CLI'da [`/resume`](https://antigravity.google/docs/cli/commands/resume/) ile konuşmayı seçin. Son geçerli testi, değişen dosyaları ve bekleyen işlemleri kontrol ettirin. Bir önceki oturumda zaman aşımına uğrayan yayın isteğini sırf özette “tamamlanmadı” yazıyor diye yeniden göndermeyin.

```text
/compact Hesaplama kararını, dokunulmayacak dosyaları,
başarısız örneği ve son başarılı test komutunu koru.
Şimdi mevcut değişiklikleri bu özetle karşılaştır.
Uygulanmış olanı tekrar uygulama. Çelişki varsa göster.
```

### Eski mesajdan yeni konuşma başlatırsam dosyalar da geri gider mi?

Hayır. App'te **Fork in Current Folder** aynı dosyalarla devam eder. **Fork in New Git Worktree** mevcut commit'ten yeni bir çalışma dizini açıp henüz commit edilmemiş değişiklikleri de kopyalamaya çalışır. Bunlara henüz Git'in izlemediği dosyalar da dahil. Eski bir mesajdan dallandığınızda sonraki düzenlemeler yeni dizinde karşınıza çıkabilir.

CLI'daki `/fork` yalnızca konuşmayı dallandırır. İki yöntemi karşılaştırmak için her iki çalışma dizininde de `git rev-parse HEAD` ve `git status --short` çıktısını kontrol edin. Aynı commit'te olmak tek başına aynı başlangıç koşullarını garanti etmez. Bulut konuşmalarında yerel dallandırma seçenekleri geçerli değil.

[Dosya ve konuşma ekleme](https://antigravity.google/docs/at-mentions/) · [Yan sorular](https://antigravity.google/docs/commands/btw/) · [Bağlamı özetleme](https://antigravity.google/docs/commands/compact/) · [Dallandırma](https://antigravity.google/docs/fork/)

## Tek ajan, Swarm veya Dynamic Workflows

Bir değişiklik üç dosyaya yayılıyorsa üç ajan açmak cazip. Üç dosyanın da aynı formül üzerinde anlaşması gerekiyorsa bir kişi karar versin. Diğerlerine o kararı bağımsız biçimde sınayabilecekleri işler verin.

- **Alt ajan.** Birinin eski örnekleri araştırmasını, diğerinin değişikliğin hangi sayfalara yayıldığını bulmasını isteyin. İkisinden de bulguya giden dosya yolunu ve satırı alın.
- **[`/boost`](https://antigravity.google/docs/boost/).** İki sekmede aynı anda yapılan bir işlemin bazen iki kez kaydedilmesi gibi, yeniden üretmesi zor tek bir sorun için kullanın. Ücretli planlarda birden çok ajan çözümü geliştirip karşı örneklerle sınar.
- **`/swarm`.** Bağımsız ama birbirinden haber alması gereken işlerde ortak bir görev panosu açar. Tüm planlarda önizleme aşamasında. Kimin hangi dosyaya yazacağını belirleyin. Çakışabilecek işlere ayrı çalışma dizinleri verin.
- **`/run-workflow`.** Aynı incelemeyi onlarca yazıya uygulayacaksanız ajanların adımlarını bir Python betiğiyle düzenler. Üretilen betikte hangi dizinlerin taranacağını, eşzamanlı iş sayısını ve hataların nasıl kaydedileceğini inceleyin.
- **`/teamwork`.** Ücretli planlarda, birkaç aşamaya yayılan büyük projeler için kapsam görüşmesi, ayrı proje dizini ve ara kontroller sağlar.
- **`/goal`.** Tamamlanma koşulu açık bir işi takip etmek için kullanın. Otomatik bir tur sınırı yok. “Siteyi iyileştir” yerine hangi testlerin geçmesi gerektiğini yazın. İzinleri ayrıca yönetirsiniz.

### Paralel çalışma için üç görev

```text
/swarm Etiket bağlantılarını yalnızca okuyarak inceleyin.
A, içerikte tanımlı etiketleri ve üretilen adresleri çıkarsın.
B, yönlendirme ve canonical kurallarını izlesin.
C, R&D, geliştirici ve hiç var olmamış bir etiketi sınasın.
Her bulguda girdi, beklenen sonuç, gözlem ve kanıt olsun.
Çelişkileri doğrulayıcı incelesin. Dosya yazmayın.
```

Bir ajanın “hepsi geçti” demesinden sonra sorduğum ilk soru “Kaç tane buldun?” olur. 321 adres beklerken 320 başarılı kontrolün arkasında bir hata da olabilir, hiç üretilmemiş bir test de. Listeyi iş başlamadan kaydedin. Sonuçları aynı listeyle eşleştirin. Bu karşılaştırma için küçük bir betik yeter. Ajanı, geriye kalan farkları açıklamak için kullanın.

[Ajan seçimi](https://antigravity.google/docs/learn/choosing-an-agent-pattern/) · [Swarm](https://antigravity.google/docs/swarm/) · [Dynamic Workflows](https://antigravity.google/docs/dynamic-workflows/) · [Teamwork](https://antigravity.google/docs/teamwork/) · [Goal](https://antigravity.google/docs/commands/goal/)

## Tarayıcıda 200 yanıtının sakladığı hata

Bir bağlantı sizi ana sayfaya atıyorsa son yanıt yine 200 olabilir. Etiket sayfası bekleyen okur açısından bağlantı bozuk. Me the Tech'teki `R&D` etiketi bu tür kontroller için iyi bir örnek. Okurun gördüğü ad, HTML kaynağında yazan metin ve URL'deki bölüm farklı biçimlerde karşınıza çıkıyor.

- Okur **R&D** görür. HTML kaynağında `R&D` görebilirsiniz.
- Bağlantımızın adresinde bu etiket `r%26d` olarak geçer. İkinci kez kodlarsanız `r%2526d` elde edersiniz.
- Bir test yalnızca son HTTP durumunu kontrol ederse yanlış etiketi veya ana sayfayı da başarılı sayabilir.

App'in yerleşik tarayıcısında veya `/browser` destekleyen bir oturumda aşağıdaki deneyi yapın. Kendi projenizde adresi ve beklenen davranışı uyarlayın.

```text
/browser https://methe.tech/blog/tag/r%26d adresini aç.
Yönlendirme olduysa son adresi ve görünen başlığı kaydet.
Sonuçlar gerçekten R&D etiketine mi ait? İlk bağlantıyı aç,
geri dön ve 390 piksel genişlikte yatay taşma var mı bak.
Başarısız ağ isteklerini ve konsol hatalarını ayrı yaz.
Göremediğin bilgiyi kontrol edilmiş sayma.
```

Bizim sitede etiket arşivlerinin `noindex, follow` taşıması bilinçli bir tercih. Var olmayan etiketin 404 vermesi de öyle. Bu yüzden olumlu örneğin yanına bir de uydurma etiket eklerim. İkisi de aynı sayfayı açarsa düzeltme henüz bitmemiştir. İlk HTTP yanıtını ayrı görmek için yönlendirmeyi takip etmeden şu komutu çalıştırabilirsiniz.

```bash
curl -sS -D - -o /dev/null 'https://methe.tech/blog/tag/r%26d'
```

Bu kabuk örneği macOS ve Linux içindir. Windows PowerShell'de `curl.exe` ve çıktı hedefi olarak `NUL` kullanabilirsiniz. Komut yanıt başlıklarını gösterir. HTML'deki canonical ve robots etiketleri için belgenin kendisini de inceleyin. [Tarayıcı araçları](https://antigravity.google/docs/browser/)

Yayın sonrasında aynı adresi bir kez de ziyaretçinin gördüğü sürümde açın. [Web yayınını doğrulama rehberinde](https://methe.tech/blogum/web-yayinini-dogrulama/) bu sonucu yayına çıkan commit ile nasıl eşleştirdiğimi anlattım.

## Hangi bilgiyi nereye kaydetmeli?

Bir sonraki konuşmada aynı talimatı yeniden yazmak üzereyken kendime şu soruyu sorarım. Bu bilgi her görevi mi ilgilendiriyor, yoksa yalnızca belirli bir işi yaparken mi gerekli?

**Her görevde geçerliyse** proje kökündeki `AGENTS.md` dosyasına kısa bir kural ekleyin. Örneğin “Bir yazının adresini değiştirirken diğer dildeki karşılığını ve gelen bağlantıları kontrol et.” Yalnızca belirli dosyalara uygulanacak kuralları `.agents/rules/` altında kapsamlandırabilirsiniz.

**Bir işlem tekrar ediyorsa** küçük bir beceri yazın. Örneğin `.agents/skills/article-check/SKILL.md` dosyasını şu içerikle başlatabilirsiniz.

```markdown
---
name: article-check
description: Bir blog yazısının iki dildeki sürümünü yayından önce denetle.
---

1. İki dosyayı ortak makale kimliğiyle bul.
2. Kart ve yazı sürelerini her dil için kendi içinde karşılaştır.
3. İki sayfanın birbirine bağlantı verdiğini doğrula.
4. Hatalı adresi, beklenen değeri ve gözlemi raporla.
5. Dosyaları değiştirme ve yayın yapma.
```

`/article-check` ile çağırın. Önce bir deneme kopyasında bir bağlantıyı bilerek bozun. Beceri sorunu yakalıyor mu bakın. Eski Markdown iş akışlarını taşırken App'teki `/migrate-workflows` seçeneğine bakın. `/learn` ise konuşmadan kalıcı bir kural veya beceri önerisi çıkarabilir. Öneriyi kaydetmeden önce müşteri verisi ve yalnızca o güne özgü talimatlar var mı okuyun.

**Her seferinde aynı sonucun çıkması gerekiyorsa** kontrolü bir teste yazın. Gerektiğinde `.agents/hooks.json` üzerinden uygun aşamada çalıştırın. Örneğin bir dosya düzenlendikten sonra biçim kontrolü yapılabilir. Bir kez başarısız bir örnekle çalıştırıp hatanın ajana ulaştığını görün.

[Kurallar](https://antigravity.google/docs/rules/) · [Beceriler](https://antigravity.google/docs/skills/) · [Eski iş akışlarını taşıma](https://antigravity.google/docs/migration/workflows-to-skills/) · [Learn](https://antigravity.google/docs/commands/learn/) · [Hooks](https://antigravity.google/docs/hooks/)

## MCP bağlantıları ve izinler

Bir araca gerçekten ihtiyacınız olduğunda önce tek bir okuma işlemi deneyin. Örneğin bir depo bağladıysanız adını, dalını ve son commit'ini sorun. Sonucu terminalinizle karşılaştırın. Yanlış depoya bakıyorsanız o noktada durmak, sonradan doğru görünen bir değişikliği ayıklamaktan çok daha kolay.

App'te MCP Servers bölümünde ilgili sunucuyu yeniden başlatabilir veya geçici olarak kapatabilirsiniz. Kullanıcı yapılandırması `~/.gemini/config/mcp_config.json` içinde. CLI'da `/mcp` ile bağlantılara bakın. Bir gecikmeden şüpheleniyorsanız aynı yerel okuma işini bağlantı açık ve kapalıyken tekrarlayın. İlk yetkilendirmeyi sonraki isteklerden ayrı ölçün.

### Onay ekranını kapatmadan önce

App'te **Request Review** ile başlarım. Desteklenen sistemlerde bazı komutlar yalıtılmış ortamda doğrudan çalışabilir. **Auto** bu ortamın dışındaki bazı işlemleri de değerlendirip kabul eder. **Turbo** terminal yalıtımını kapatır ve dosya erişimini genişletir. CLI'ın başlangıç davranışı hesap ve işletim sistemine göre değişebildiğinden [`/permissions`](https://antigravity.google/docs/cli/commands/permissions/) ile etkin ayarlara bakın.

Tanımadığınız bir projede kancaları, yerel sunucu komutlarını ve iş akışı betiklerini inceleyin. Workspace Trust etkinse çok klasörlü projedeki tek bir klasör bile güvenilir olarak işaretlenmediğinde App tüm projeyi Restricted Mode'da tutar. Bir aracın neden görünmediğini araştırırken bu durumu da hesaba katın.

[MCP](https://antigravity.google/docs/mcp/) · [İzinler](https://antigravity.google/docs/permissions/) · [Terminal yalıtımı](https://antigravity.google/docs/sandbox/) · [Projeye güven](https://antigravity.google/docs/workspace-trust/)

## gdp-agy ile ChatGPT'deki işi Antigravity'de devralmak

Diyelim ki B örneğinin dört dakika sürmesi gerektiğini ChatGPT'de hesapladınız. Ertesi sabah Antigravity'yi açtınız, blog kartında yine altı dakika yazıyor. Hesaplama kodu değişti mi? Test çalıştı mı? Baktığınız sayfa hangi sürümden üretildi?

Me the Tech'te [Antigravity için Git Diff Patcher eklentisini (gdp-agy)](https://github.com/methetech/gdp-agy) böyle durumlar için geliştirdik. Antigravity'nin kendi editörünü, aramasını ve terminalini kullanmaya devam ediyorsunuz. Eklenti GDP'ye MCP üzerinden bağlanıyor. Beraberinde gelen altı beceriden biri olan `resume-interrupted-work`, [yeni bir sohbette işe kaldığınız yerden devam etmenize](https://methe.tech/yardim/gdp/uzun-konusmaya-yeni-sohbette-devam-etme/) yardımcı oluyor.

Kurulum için Antigravity CLI'da şu komutu çalıştırın.

```bash
agy plugin install https://github.com/methetech/gdp-agy
```

Tarayıcı açıldığında [GDP'ye giriş yapın](https://methe.tech/yardim/gdp/antigravity-gdp-baglantisi/). ChatGPT'de GDP'ye bağlandığınız hesabı seçin. Masaüstü çevrimdışıyken de son görev kaydını okuyabilirsiniz. Yerel depoyu GDP üzerinden incelemek için yetkili GDP Desktop veya GDP Node çevrimiçi olmalı.

Sohbeti değiştirmeden önce ChatGPT'den beklenen sonucu, değiştirdiği dosyaları ve son test çıktısını GDP'deki göreve kaydetmesini isteyin. Sonra Antigravity'de şu mesajı deneyin.

```text
GDP'de okuma süresi görevini bul. Son görev kaydını göster.
Depoyu ve dalı doğrula. Mevcut değişiklikleri kayıtla karşılaştır.
Hesaplama kodu üzerinde çalışan başka bir ajan var mı?
B örneği için tamamlanan son testin sonucunu ve o zamandan
beri nelerin değiştiğini göster. Sonuç yoksa belirt.
Dosyalara dokunma.
```

[Başka bir ajan hesaplama kodunu düzenliyorsa](https://methe.tech/yardim/gdp/gdpde-paralel-calismayi-koordine-etmek/) o dosyaya dokunmadan kartın sayıyı nereden aldığını incelerim. [Son testte](https://methe.tech/yardim/gdp/testleri-ve-kontrolleri-calistirma/) B için zaten dört dakika çıktıysa formülü tekrar değiştirmeden önce kartın hangi derlemeden geldiğine bakarım.

## Bilgisayarı kapatırsanız iş nerede sürer?

**Remote Control** ile telefondan kendi makinenizdeki oturumu yönetirsiniz. Yerel dosyalarınıza erişebilirsiniz, ancak makineniz açık kalmalı. **SSH** ile çalışma uzak Linux makinesinde gerçekleşir. **Remote Agents** ise bulutta çalışır. Bilgisayarınızdaki son düzenlemelerin buluta ulaştığını varsaymayın. Önce ajana hangi dalı ve commit'i gördüğünü sorun.

`/schedule` açık konuşmaya daha sonra dönmek için uygundur. Örneğin on dakika sonra derlemeye tekrar bakmasını isteyin. Oturum ve onu çalıştıran makine açık kalmalı. Her pazartesi tekrarlanacak bir rapor için `/automation` kullanın. Bulut otomasyonlarının plan koşulları normal Remote Agents erişiminden farklı. Yerel otomasyonda aynı konuşmayı sürdürmeyi veya her çalışmada yeni bir konuşma açmayı seçebilirsiniz.

Ben haftalık bağlantı kontrolünde yeni bir konuşmayla başlar, önceki sonuçları tarihli bir dosyadan okuturum. İlk denemeyi başında bekleyerek yaparım. Gözetimsiz çalışırken onay gerektiren bir işlem otomatik reddedilebilir. “Sıfır hata” yanında kaç adresin gerçekten kontrol edildiğini bu yüzden görmek isterim.

[Uzaktan çalışma](https://antigravity.google/docs/learn/working-remotely/) · [Zamanlama](https://antigravity.google/docs/commands/schedule/) · [Otomasyon](https://antigravity.google/docs/commands/automation/)

## Değişikliği kabul etmeden önce

App'te yanıtın altındaki **Review** ile o turda yapılan işi açın. Sonra projenin tamamındaki değişikliklerle karşılaştırın. CLI'da [`/diff`](https://antigravity.google/docs/cli/commands/diff/) ile tur bazında veya tüm çalışma dizininde inceleme yapabilirsiniz. Satıra yorum bırakırken “olmamış” yerine bozulacak girdiyi yazın. Örneğin “Bu satır `R&D` için ikinci kez kodlama yapıyor, son URL'yi göster.”

Son bir kontrolü terminalden tek seferde de isteyebilirsiniz. Bu örnekte `-p` komutu bir kez çalıştırır. JSON seçeneği yanıtı başka bir programın okuyabileceği biçime sokar.

```bash
agy -p "Değişen dosyaları ve eksik testleri listele. Düzenleme yapma." --output-format json
```

Bir program bu çıktıyı kullanacaksa test komutunun gerçek çıkış kodunu ayrıca okuyun. Ajanın düzgün bir JSON döndürmesi ile testin geçmesi farklı olaylar. [CLI çıktıları](https://antigravity.google/docs/cli/headless/) · [Değişiklik inceleme](https://antigravity.google/docs/review-changes/)

Okuma süresini düzelten ajan bana “bitti” dediğinde önce blog listesini açacağım. Yazının kaç dakika sürdüğüne bakacağım. Sonra yazıyı açacağım. Aynı rakamı görüyor muyum? Dili değiştirip o dilin listesine döndüğümde de iki sayı tutuyor mu? Bu dört tıklama, işi tarif ederken yazdığım ilk cümlenin gerçekten karşılanıp karşılanmadığını gösteriyor.

## Google Antigravity hakkında sık sorulan sorular

### Google Antigravity neden yavaşlıyor veya donuyor?

Yavaşlamaların çoğu üç nedenden birine dayanır: çok uzun konuşmalar veya açık diff/tarayıcı panellerinin yarattığı arayüz gecikmesi, araç ve MCP tur süreleri ya da onay bekleyen veya geliştirme sunucusu portu tutan arka plan komutları. Önce araç gerektirmeyen yeni bir sohbette yazma hızını sınayarak arayüz gecikmesini model veya izin gecikmesinden ayırın ve güncel sürümde olduğunuzu doğrulayın (App 2.40.1+ aşırı arka plan disk yazımını düzeltti).

### GPU başlatma bayrakları Google Antigravity'yi hızlandırır mı?

Güvenilir biçimde hayır. Genel GPU bayrakları, farklı donanımlarda tekrarlanabilir bir kazanç sunmadan sürücü düzeltmelerini devre dışı bırakır. Bayrak değiştirmek yerine aynı commit üzerinde ilk yanıt, ilk araç çağrısı ve geçen ilk test süresini ölçün; ağır diff/tarayıcı panellerini kapatın ve `/compact` kullanın.

### Google Antigravity'de hangi modeli seçmeliyim?

Rutin düzeltmeler, birim testleri ve kapsamı net düzenlemeler için tüm planlarda açık olan **Gemini Helium** ile başlayın. Eşzamanlılık, mimari sınırlar veya bağımsız ikinci görüş gereken zor kararlarda uygun ücretli planlardaki **Gemini Neon**, **Carbon** ya da **Claude Opus 5.5 / Sonnet 5.5** modellerine geçin; planlama ile uygulamayı ayırmak için **Orchestrator** kullanın.
