# Google Antigravity Kullanım Kılavuzu 2026

> **Canlı Kanonik Sayfa:** https://methe.tech/blogum/google-antigravity-kullanim-kilavuzu-2026/  
> **İngilizce Sürüm:** [https://methe.tech/blog/google-antigravity-user-manual-2026/](../../en/blog/blog-google-antigravity-user-manual-2026.md)  
> **MCP `doc_id`:** `blog-google-antigravity-user-manual-2026` · **Koleksiyon:** `blog` · **Güncelleme:** 2026-12-29

Arama kutusuna iz yazınca İzmir neden çıkmıyor? İlk projeyi açmaktan ajanın yazdığı kodu tarayıcıda sınamaya kadar birlikte ilerleyelim.

---

## İlk oturumda ne yapacağız?

Bir arama kutusuna `iz` yazdığınızda **İzmir** çıksın istiyorsunuz. Peki `ığ` yazınca **Iğdır** çıkıyor mu? JavaScript'te birkaç satırda yazacağınız bir filtre ikisini de gözden kaçırabilir. Antigravity'yi ilk kez deneyecek olsam bu örnekle başlardım. Ajanın sorunu çözüp çözmediğini anlamak için kutuya iki harf yazmak yetiyor.

Önce hatayı bir testle göstereceğiz. Ardından ajanın planını okuyup tek dosyada değişiklik yapmasını isteyeceğiz. Sonucu tarayıcıda kendimiz de deneyeceğiz. Bilgisayarınızda Git ve [yerleşik test aracını](https://nodejs.org/api/test.html) destekleyen güncel bir Node.js sürümü olması yeterli. Tarayıcı adımı için Python 3 veya kullandığınız bir yerel web sunucusu iş görür. Örnekte npm paketi kurmayacağız.

**29 Aralık 2026 güncellemesi.** Bu yazının 8 Nisan'daki ilk sürümünde editörle Agent Manager arasında geçiş yapıyorduk. Google, [19 Mayıs'ta Antigravity 2.0'ı](https://antigravity.google/blog/introducing-google-antigravity-2/) ayrı bir masaüstü uygulaması olarak çıkardı. Aşağıda bu uygulamanın Software Engineering ekran düzenini kullanıyorum. Uygulama, terminal ve editör eklentilerinin [sürüm notları](https://antigravity.google/docs/changelog/) ayrı tutuluyor.

## Masaüstü uygulaması mı, terminal mi, editör mü?

İlk denemede **Antigravity App** ile başlayın. Aynı pencerede konuşmanın yanına planı, terminali veya denediğiniz sayfayı açabilirsiniz. Bir proje oluşturarak ajanın hangi klasörlerde çalışacağını belirlersiniz. Her konuşmada o proje için ayrı bir görev verebilirsiniz.

- **Terminalde çalışıyorsanız** [Antigravity CLI](https://antigravity.google/docs/cli/using/) kullanın. Programı proje klasöründe `agy` yazarak açarsınız. Eğik çizgiyle başlayan komutları açılan sohbet satırına yazın.
- **Editörünüzden ayrılmak istemiyorsanız** kullandığınız editörün eklentisini kurun. Örneğin [VS Code eklentisinde](https://antigravity.google/docs/ide/extensions/vscode/) kodunuz açıkken yan panelden ajanla konuşabilirsiniz.
- **Kendi bilgisayarınızdan uzaktaysanız** [web uygulamasından](https://antigravity.google.com/) eşleştirdiğiniz makineye bağlanabilir veya bulutta bir oturum açabilirsiniz. İkisinde de aynı dosyaları göreceğinizi varsaymayın. Yazının sonunda bu farkı örnekle ele alacağız.

Model değiştirmenin hızınıza etkisini ölçmek, kota uyarısını çözmek veya Swarm ile tek ajanı karşılaştırmak için [Google Antigravity İpuçları](https://methe.tech/blogum/antigravity-ipuclari/) yazısına geçebilirsiniz. Burada tek bir işi başından sonuna kadar götüreceğiz.

## Antigravity'yi kurun ve hesabınızı kontrol edin

1. [Google'ın kurulum sayfasında](https://antigravity.google/docs/getting-started/) işletim sisteminizi seçin. Windows'ta işlemcinize uygun kurulum dosyasını çalıştırın. macOS'te disk görüntüsünü açıp uygulamayı Applications klasörüne sürükleyin. Linux'ta dağıtımınıza göre Debian paketini veya AppImage dosyasını kullanabilirsiniz.
2. Uygulamayı açıp **Sign in** seçeneğine tıklayın. Tarayıcıda oturum açtıktan sonra uygulamaya dönüp seçili hesaba bakın. İş hesabınızın planı ve erişebildiği araçlar kişisel hesabınızdan farklı olabilir.
3. **Settings → General → Interface Layout** altında **Software Engineering** düzenini seçin. İlk denemede diğer ayarları olduğu gibi bırakabilirsiniz.

Terminal sürümünü de kullanacaksanız kurulum sayfasındaki CLI sekmesini izleyin. Yeni bir terminal açıp `agy --version` çalıştırın. Birazdan kullanacağımız diğer iki aracı `node --version` ve `git --version` ile ayrı ayrı kontrol edin.

<div class="article-troubleshoot">

### Uygulama açılıyor ama terminal agy komutunu tanımıyor

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Belirti</div>

Terminalde `agy: command not found` benzeri bir hata görüyorsunuz.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">Ne yapmalı?</div>

Önce CLI kurulumunu yaptığınızdan emin olun. Yeni bir terminalde macOS veya Linux için `command -v agy`, PowerShell için `Get-Command agy` çalıştırın. Sonuç alamazsanız [PATH ayarlarını](https://antigravity.google/docs/cli/troubleshooting/) inceleyin. Tarayıcıda giriş yaptığınız halde uygulama giriş ekranında kalıyorsa [oturum açma sorunlarına](https://antigravity.google/docs/troubleshooting/) bakın.

</div>

</div>

## Projeyi açın ve dosyaların nerede değişeceğini seçin

Deneme projelerinizi tuttuğunuz klasörde bir terminal açın. Daha önce `city-search` adında bir klasör oluşturduysanız bu deneme için başka bir ad seçin.

```bash
git init city-search
cd city-search
git status --short --branch
```

Uygulamanın sol tarafında **New Project** simgesine, ardından **Add Folder** düğmesine basın. `city-search` klasörünü seçin ve **Create** ile projeyi oluşturun. Ben ilk mesajda ajandan şunu isterdim.

```text
Bulunduğun klasörü, Git dalını ve gördüğün dosyaları göster.
Henüz ilk commit yapılmadıysa bunu belirt.
Dosyalarda değişiklik yapma.
```

Uygulama çalışma yerini sorunca **Local** seçin. Terminalde baktığınız dosyalarla ajanın değişiklik yapacağı dosyalar artık aynı yerde olmalı. Yeni oluşturduğunuz depoda henüz dosya ve commit bulunmaması normal.

**New Worktree** seçeneği konuşma için ayrı bir Git çalışma dizini açar. İlk commit'ten sonra iki çözümü karşılaştırmak isterseniz bunu deneyin. Testi de değişikliğin yapıldığı dizinde çalıştırın. Birden fazla klasör eklediyseniz Git dışında kalan klasörlerin iki oturum tarafından da kullanılabileceğini unutmayın. [Projeler ve çalışma dizinleri](https://antigravity.google/docs/projects/)

<div class="article-troubleshoot">

### Çalışma dizini seçimi karşıma çıkmadı

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Belirti</div>

Yeni konuşma doğrudan proje klasöründe başladı.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">Ne yapmalı?</div>

Knowledge Work düzeninde uygulama proje klasörlerinde çalışır. Software Engineering düzenindeyseniz doğru Git deposunu açtığınızı kontrol edin. Bu örnekte Local yeterli.

</div>

</div>

## Modeli seçin ve kalan kotanıza bakın

Mesaj kutusunun yanındaki model seçiciyi açın. Üç şehirlik örnekte ben **Gemini Helium** ile başlardım. Girdiyi ve beklenen sonucu biliyoruz. Testi tekrar çalıştırmak birkaç saniye sürüyor. Sorunun hangi adımda çıktığını görmeden model değiştirmeye gerek yok.

Google'ın 29 Aralık tarihindeki [model tablosuna](https://antigravity.google/docs/models/) göre **Helium** ve **Hydrogen** bütün planlarda var. **Neon** ve **Carbon** için erişim plana bağlı. Uygun hesaplarda **Claude Sonnet 5.5** ve **Claude Opus 5.5** seçeneklerini de görebilirsiniz. High veya Extra gibi seçenekler modelin akıl yürütmeye ne kadar kaynak ayıracağını belirliyor. Bu örnekte mevcut ayarı koruyabilirsiniz.

Seçicide **Orchestrator** varsa bir modele planlama ve inceleme, diğerine düzenleme ve test işi verebilirsiniz. Örneğin birkaç paketi etkileyen bir değişikliği Neon ile planlayıp Helium ile uygulayabilirsiniz. Bu küçük filtre için tek modelle devam ederdim.

Kişisel hesapta **Settings → Usage** ekranından hangi kotayı tükettiğinize ve ne zaman yenileneceğine bakın. CLI'da `/usage` ile kullanım durumunu, `/credits` ile kredi bakiyesini görebilirsiniz. Ek harcamayı açmadan önce [planınızın hangi kullanımları kapsadığını](https://antigravity.google/docs/plans/) kontrol edin.

[Google'ın hesap kılavuzu](https://antigravity.google/docs/install/) kişisel Gemini API anahtarı ve Google Cloud bağlantısı seçeneklerini de açıklıyor. Kişisel anahtar eklediğinizde yerel Gemini istekleriniz API hesabınıza yansıyabilir. Bu örnek için Antigravity erişimi olan bir Google hesabı yeterli. Vertex AI ayarı yapmanız veya SDK kurmanız gerekmiyor.

## Ajan hangi komutları çalıştırabilsin?

Uygulamada **Settings → Permissions** ekranını açın. İlk proje için **Request Review** seçiyorum. Terminal yalıtımı destekleniyorsa ajan bu ortamda bazı komutları size sormadan çalıştırabilir. Ağ bağlantısı veya bu ortamın dışına erişim gerektiğinde kararı size bırakabilir.

Bir onay penceresi açıldığında komutu, çalışacağı klasörü ve dokunacağı dosyaları okuyun. Örneğin `node --test search.test.mjs` yerel testi çalıştıracak. Ajan bir veritabanı kurmak veya yerel sayfayı internete açmak isterse hangi adımın bunu gerektirdiğini sorun. Üzerinde çalıştığımız veri bir dizideki üç şehir adından ibaret.

**Auto**, yalıtılmış ortamın dışındaki bazı işlemleri de otomatik değerlendirebilir. **Turbo** terminal yalıtımını kapatır ve dosya erişimini genişletir. CLI'ın başlangıç ayarı değişebildiğinden `/permissions` ile etkin izinleri görün. Mesajda “dosyalara dokunma” diyerek beklentinizi belirtirsiniz. Uygulamanın hangi işlemlere izin vereceğini ayrıca [izin ayarlarından](https://antigravity.google/docs/permissions/) belirlersiniz.

<div class="article-troubleshoot">

### Proje Restricted Mode ile açıldı

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Belirti</div>

Projeye ekli bir kanca veya yerel araç çalışmıyor.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">Ne yapmalı?</div>

Klasöre güvenmeden önce depodaki betikleri ve yapılandırmayı okuyun. [Workspace Trust](https://antigravity.google/docs/workspace-trust/) etkinse tek bir klasör yüzünden bütün proje kısıtlanabilir. İşinizle ilgisi olmayan klasörü projeden çıkarabilirsiniz.

</div>

</div>

## Düzeltme istemeden önce hatayı görün

Aşağıdaki iki dosyayı `city-search` klasörüne UTF-8 olarak kaydedin. İstediğiniz metin editörünü kullanabilirsiniz. İlk dosya olan `search.mjs` içine bilerek bir hata koydum.

```js
const cities = ['Ankara', 'İzmir', 'Iğdır']

export function findCities(input) {
  const query = input.trim().toLowerCase()
  return cities.filter(city => city.toLowerCase().includes(query))
}
```

İkinci dosyanın adı `search.test.mjs`. Ankara'yı kontrol amacıyla kullanıyoruz. Bu test geçerse filtre boşlukları temizliyor ve şehrin adını kısmen yazdığımızda da eşleşme buluyor demektir.

```js
import { test } from 'node:test'
import assert from 'node:assert/strict'
import { findCities } from './search.mjs'

test('Ankara', () => {
  assert.deepEqual(findCities('  ANK '), ['Ankara'])
})

test('İzmir', () => {
  assert.deepEqual(findCities('iz'), ['İzmir'])
})

test('Iğdır', () => {
  assert.deepEqual(findCities('ığ'), ['Iğdır'])
})
```

Proje klasöründeki terminalden testi çalıştırın.

```bash
node --test search.test.mjs
```

**İlk çalıştırmada bir test geçmeli, ikisi başarısız olmalı.** Ankara geçer. İzmir ve Iğdır bulunamaz. Node modülü bulamadığını söylüyorsa arama koduna geçmeden önce dosya adlarına ve import satırındaki `./` kısmına bakın.

Bu deneme deposunda ilk commit'i hatanın görüldüğü haliyle alıyorum. Birazdan Review ekranında ajanın hangi satırları değiştirdiğini daha kolay göreceğim. Commit'ten önce eklediğiniz dosyaları inceleyin. Git kimlik bilgilerinizi ayarlamanızı isterse dosyaların bir kopyasını saklayıp Git adımlarını sonraya bırakabilirsiniz.

```bash
git add search.mjs search.test.mjs
git diff --cached
git commit -m "Reproduce the Turkish city search bug"
```

## Plan isteyin ve yanlış varsayımı düzeltin

Uygulamada `@` yazıp önerilerden iki dosyayı da seçin. [Kodun bir bölümünü veya terminal çıktısını](https://antigravity.google/docs/at-mentions/) mesaja ekleyebilirsiniz. Ben başarısız olan testi seçip şöyle yazardım.

```text
/plan 'iz' yazınca İzmir, 'ığ' yazınca Iğdır neden bulunamıyor?
Sorgu da şehir adları da Türkçe. Sonuçta adların yazımını koru.
Arama kutusu boşsa tüm şehirleri göster.
Paket ekleme. Yalnızca search.mjs için değişiklik öner.
Planı incelememi bekle.
```

[Implementation Plan](https://antigravity.google/docs/implementation-plan/) kartını açın. Koddan önce ajanın neyi doğru sonuç saydığına bakın. “Türkçe karakterleri sadeleştirelim” yazıyorsa şu soruyu sorun. **igdir yazan biri Iğdır'ı bulabilsin mi?** Bizim örneğimizde cevap hayır. Bir seyahat sitesinde evet diyebilirsiniz. Bu karar testlerin sonucunu değiştirir.

Planın ilgili kısmına yorum bırakıp düzeltilmesini isteyin. Beklediğiniz davranışı gördüğünüzde **Proceed** ile devam edin ve ajandan mevcut testleri çalıştırmasını isteyin. [`/plan` komutunun](https://antigravity.google/docs/plan/) bu örnekteki faydası, ürünle ilgili bu kararı kod yazılmadan verebilmeniz.

## Düzeltmeyi okuyun ve eksik testleri ekleyin

Önce `node --test search.test.mjs` komutunu yeniden çalıştırın. İlk üç testin beklenen sonuçları değişmeden geçmesi gerekiyor. Ajanın önerisini karşılaştırabileceğiniz bir çözüm şöyle.

```js
const cities = ['Ankara', 'İzmir', 'Iğdır']

function key(text) {
  return text.normalize('NFC').toLocaleLowerCase('tr')
}

export function findCities(input) {
  const query = key(input.trim())
  return cities.filter(city => key(city).includes(query))
}
```

Varsayılan küçük harfe çevirme işlemi `İ` harfini küçük `i` ve arkasına eklenen bir nokta olarak yazabiliyor. Arama sırasında `i` ile `z` arasına gözle seçemediğiniz bir karakter giriyor. Türkçede `İ` ile `i`, `I` ile `ı` eşleşir. [Dile göre küçük harfe çevirme](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/toLocaleLowerCase) bu eşleşmeleri uygular. [NFC normalizasyonu](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/normalize) ise tek harfle yazılan `İ` ile ayrı bir `I` ve birleştirici noktadan oluşan yazımı aynı biçime getirir.

Dönüştürdüğümüz metni nerede kullandığımıza dikkat edin. Karşılaştırmayı iki arama anahtarıyla yapıyoruz. Ekrana göndereceğimiz sonuçlarda şehirlerin özgün yazımını koruyoruz. Şimdi aşağıdaki üç testi ajana ekletin veya kendiniz dosyanın sonuna bir kez ekleyin.

```js
test('NFC', () => {
  assert.deepEqual(findCities('I\u0307z'), ['İzmir'])
})

test('igdir', () => {
  assert.deepEqual(findCities('igdir'), [])
})

test('empty query', () => {
  assert.deepEqual(findCities('   '), ['Ankara', 'İzmir', 'Iğdır'])
})
```

Bu kez **altı test de geçmeli**. Son test şehirlerin sırasını da denetliyor. Ajan üç şehri tek tek özel koşullarla eşleştirmişse dosyanın bir deneme kopyasına `İzmit` ekleyin. `iz` yazınca iki şehri de bulabilmelisiniz. Asıl örnekteki listeyi olduğu gibi bırakın.

## Aynı aramayı tarayıcıda deneyin

Fonksiyonun testten geçmesi aklımdaki bir soruyu yanıtlamıyor. Sayfa gerçekten o fonksiyonu mu çağırıyor? Aşağıdaki dosyayı `search.mjs` ile aynı klasöre `index.html` adıyla kaydedin.

```html
<!doctype html>
<html lang="tr">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Şehir ara</title>
<label>Şehir <input id="q" type="search"></label>
<p id="result" role="status"></p>
<script type="module">
  import { findCities } from './search.mjs'
  const q = document.querySelector('#q')
  const result = document.querySelector('#result')
  function draw() {
    result.textContent = findCities(q.value).join(', ') || 'Sonuç yok'
  }
  q.addEventListener('input', draw)
  draw()
</script>
</html>
```

Deneme klasörünün içinde bir [yerel sunucu](https://docs.python.org/3/library/http.server.html) başlatın. Windows'ta Python Launcher kuruluysa `py -m http.server 8000 --bind 127.0.0.1` kullanabilirsiniz. Yalnızca deneme dosyalarının bulunduğu klasörü sunun.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Tarayıcıda `http://127.0.0.1:8000/` adresini açın. Terminal çalışmaya devam etsin. Antigravity App'te ajandan sayfayı yerleşik tarayıcıda denemesini isteyebilirsiniz. Chrome bağlantısı kullanan bir sürümdeyseniz [tarayıcı kurulumuna](https://antigravity.google/docs/browser/) bakın. Desteklenen oturumlarda isteğin başına `/browser` ekleyebilirsiniz.

```text
http://127.0.0.1:8000/ adresini aç. İlk gördüğün listeyi kaydet.
Arama kutusuna sırayla iz, ığ ve igdir yaz.
Her denemede önceki metni sil. En sonunda kutuyu boşalt.
Her adımda ekranda ne gördüğünü ve varsa konsol hatasını yaz.
Dosyaları değiştirme. Sayfaya ulaşamazsan tarayıcının hangi
makinede çalıştığını belirt.
```

Sırasıyla üç şehri, İzmir'i, Iğdır'ı, **Sonuç yok** yazısını ve yeniden üç şehri görmelisiniz. Bir adımı kendiniz de deneyin. İşiniz bitince sunucuyu çalıştırdığınız terminalde `Ctrl+C` ile durdurun.

<div class="article-troubleshoot">

### Arama kutusu görünüyor ama liste boş

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Belirti</div>

Node altı testi de geçiyor. Sayfaya yazı yazdığınızda hiçbir şey değişmiyor.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">Ne yapmalı?</div>

Adresin `http://` ile başladığına bakın. Tarayıcı konsolunu ve `search.mjs` isteğini inceleyin. Dosya bulunamadığında, sunucu JavaScript yerine HTML döndürdüğünde veya sunucuyu yanlış klasörde başlattığınızda arama kutusu yine de görünebilir.

</div>

</div>

## Review ekranında neye bakmalı?

**Overview → Review** yolunu izleyip **Uncommitted** görünümünü seçin. Burada commit için ayırdığınız ve henüz ayırmadığınız dosyaları birlikte görürsünüz. Bir ajan yanıtının altındaki Review bağlantısı o turda yapılanları gösterir. Başlıkta **For Turn** yazıyorsa filtreyi kaldırıp değişikliklerin tamamını inceleyin. [Review ekranının kullanımı](https://antigravity.google/docs/review-changes/)

İlk olarak test dosyasını açın. `iz` için beklenen sonuç yine `['İzmir']` mi? Sonra fonksiyona bakın. İki taraf da aynı kurala göre mi dönüştürülüyor? Son olarak `index.html` dosyasının az önce okuduğunuz modülü kullandığını kontrol edin. Sayfaya ikinci bir filtre kopyalandıysa bir sonraki düzeltmede test ve tarayıcı birbirinden kopabilir.

Bir satıra yorum bırakacak olsam “Kullanıcı kutuyu temizlediğinde bu satır ne döndürüyor, bunu hangi test kontrol ediyor?” diye sorarım. Ajan bir [Walkthrough](https://antigravity.google/docs/walkthrough/) hazırladıysa yazdıklarını terminal çıktısı ve tarayıcıdaki sonuçlarla karşılaştırın. Çalışan komutu, altı testin sonucunu ve sayfada görülen davranışı özette bulabilmelisiniz.

## Doğru dosyaları kaydedin ve hatadan geri dönün

İlk commit'i aldıysanız şu anda iki JavaScript dosyasının değiştiğini ve bir HTML dosyası eklendiğini görmelisiniz. Review ekranında her dosyanın yanındaki artı işaretiyle onu commit'e ekleyin. Listeyi okuyun ve **Include unstaged changes** kutusunu boş bırakın. Aynı işlemi terminalde yapmak isterseniz aşağıdaki komutları tek tek çalıştırın. Son komuttan önce değişiklikleri okuyun.

```bash
node --test search.test.mjs
git status --short
git add search.mjs search.test.mjs index.html
git diff --cached
git commit -m "Fix Turkish city search and add a browser example"
```

Commit ile yerel bir kayıt alırsınız. Push ile commit'leri uzak depoya gönderirsiniz. Sitenin ne zaman güncelleneceği projenizin yayın sürecine bağlıdır. Bu örneği kendi bilgisayarımızda bitiriyoruz. Gerçek bir site için [web yayınını doğrulama rehberine](https://methe.tech/blogum/web-yayinini-dogrulama/) bakabilirsiniz.

<div class="article-troubleshoot">

### Ajan kendi düzenlediğim dosyaya da dokundu

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Belirti</div>

Konuşmanın son adımını geri almak, kendi yazdıklarınızı korumak istiyorsunuz.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">Ne yapmalı?</div>

Önce dosyanın kopyasını alın. App'te **Confirm Undo** penceresindeki **Revert file changes** işaretini kaldırırsanız konuşmayı geri alırken dosyalarınız korunur. CLI'daki [`/rewind`](https://antigravity.google/docs/cli/conversations/) dosya değişikliklerini de geri alabilir. Review ekranındaki **Discard unstaged changes** henüz Git'in izlemediği dosyaları anında silebilir. Önce farkları okuyun.

</div>

</div>

## Terminalde aynı işe dönün

`city-search` klasöründe bir terminal açın ve `agy` çalıştırın. CLI oturum açmanızı isterse tarayıcıdaki adımları izleyin. Yeni bir konuşmada üç dosyayı değiştirmeden incelemesini isteyin. Masaüstü uygulamasındaki konuşmayı yeniden yazmanız gerekmiyor.

- `/diff` ile [değişiklikleri](https://antigravity.google/docs/cli/commands/diff/) inceleyin. Düzeltmeyi commit ettiyseniz commit geçmişine bakın.
- `/resume` ile [önceki CLI konuşmalarından](https://antigravity.google/docs/cli/commands/resume/) birini seçin. Komutu hangi dizinde çalıştırdığınız önemli. Bir üst klasörden başlatınca farklı bir liste görebilirsiniz.
- App'te [geçmiş konuşmaları aramak](https://antigravity.google/docs/search/) için Windows veya Linux'ta `Ctrl+K`, macOS'te `Cmd+K` kullanın. Arama kutusuna `igdir` gibi ayırt edici bir kelime yazın.

Ben bir projeye geri döndüğümde ajana dosyaları açmadan cevaplayamayacağı bir soru soruyorum.

```text
search.test.mjs dosyasını ve Git'in güncel durumunu incele.
'igdir' yazan birinin Iğdır'ı bulması gerekiyor mu?
Bunu gösteren testi bul. Test dosyasını çalıştır ve
mevcut kodun bu karara uyup uymadığını söyle.
```

Ajan “evet” derse kaydettiğiniz ürün kararıyla ajanın varsayımı arasındaki farkı yakalamış oldunuz.

## Proje kurallarını ve tekrarlanan kontrolleri kaydedin

Kalıcı olmasını istediğiniz kararı proje kökündeki `AGENTS.md` dosyasına yazın. Dosya zaten varsa önce okuyun ve yalnızca eksik kısmı ekleyin. Buradan sonraki eklemeler isteğe bağlı.

```markdown
Şehir adlarını karşılaştırırken Türkçe büyük ve küçük harf kurallarını kullan.
Sonuçlarda şehirlerin özgün yazımını ve sırasını koru.
Filtreyi değiştirdiğinde node --test search.test.mjs çalıştır.
```

Gerektiğinde adıyla çağırmak istediğiniz bir inceleme için `.agents/skills/check-city-search/SKILL.md` dosyasını şu içerikle oluşturabilirsiniz.

```markdown
---
name: check-city-search
description: Şehir aramasının davranışı değiştiğinde filtreyi incele.
---

1. node --test search.test.mjs çalıştır ve sonucu bildir.
2. Sayfanın kullandığı modülle test edilen modülü karşılaştır.
3. Tarayıcıda doğrulayamadığın adımları yaz. Dosyaları değiştirme.
```

Yeni bir konuşmada `/check-city-search` komutunu deneyin. [Kurallar](https://antigravity.google/docs/rules/) proje boyunca geçerli talimatları, [beceriler](https://antigravity.google/docs/skills/) ise belirli bir işin nasıl yapılacağını saklar. Eski Markdown iş akışları için [taşıma kılavuzuna](https://antigravity.google/docs/migration/workflows-to-skills/) bakın. Bir komutun belirli bir olayda otomatik çalışmasını istiyorsanız [kanca](https://antigravity.google/docs/hooks/) kullanabilirsiniz. Etkinleştirmeden önce komutu okuyun ve hata verdiğinde ne olduğunu deneyin.

## Bir araç bağlayın ve işi başka bir ajana devredin

[Model Context Protocol sunucusu](https://antigravity.google/docs/mcp/) ajanın harici bir hizmetteki araçları kullanmasını sağlar. App'te **Plugins → Installed → MCP Servers → Add MCP Server** yolunu izleyin. Sunucuyu kimin işlettiğini ve sizden istediği izinleri kontrol edin. İlk denemede hesabınıza açık projeleri listelemek gibi bir okuma işlemi seçin.

Bir [eklenti](https://antigravity.google/docs/plugins/) sunucu bağlantısını, kuralları ve becerileri bir araya getirebilir. Örneğin Me the Tech'te geliştirdiğimiz bağımsız Git Diff Patcher eklentisi [gdp-agy](https://github.com/methetech/gdp-agy) bu şekilde çalışıyor. Denemek isterseniz CLI üzerinden kurup [Antigravity ile GDP bağlantısı](https://methe.tech/yardim/gdp/antigravity-gdp-baglantisi/) adımlarını izleyin. Eklenti GDP bağlantısını içeriyor. Aynı sunucuyu ikinci kez eklemeniz gerekmiyor.

```bash
agy plugin install https://github.com/methetech/gdp-agy
```

Şehir aramasını başka bir ajana devredeceğinizi düşünün. İlk ajandan `igdir` kararını, test ettiği commit'i ve altı testin sonucunu GDP'deki göreve kaydetmesini isteyin. Yeni oturumda aynı GDP hesabıyla bağlanın. İkinci ajandan, değişiklik önermeden önce bu kaydı bulup açık depoyla karşılaştırmasını isteyin.

<div class="article-troubleshoot">

### GDP görevi buluyor ama klasörü okuyamıyor

<div class="troubleshoot-issues-block">

<div class="troubleshoot-subheading">Belirti</div>

Kayıtlı kararı görebiliyorsunuz. İlgili depo listede yok.

</div>

<div class="troubleshoot-actions-block">

<div class="troubleshoot-subheading">Ne yapmalı?</div>

Hangi cihazın çevrimiçi olduğunu ve hangi çalışma alanını paylaştığını kontrol edin. GDP üzerinden yerel dosya okumak için yetkili bir GDP Desktop veya Node bağlantısı gerekir. Antigravity kendi yerel editörünü kullanmaya devam edebilir. [Önerilen değişikliği inceleme](https://methe.tech/yardim/gdp/onerilen-degisikligi-inceleme/)

</div>

</div>

## İki çözümü dosyaları karıştırmadan deneyin

Başta kenara ayırdığımız karara dönelim. Türkçe klavyesi olmayan müşteriler `igdir` yazınca Iğdır'ı bulmak istiyorsa ne yapacağız? Altı testin geçtiği çalışma dizinini olduğu gibi bırakın. Uygulamada tamamlanmış bir yanıtın menüsünden **Fork Conversation → Fork in New Git Worktree** seçin ve ikinci çözümü orada deneyin.

Ajandan Türkçe karakterleri sadeleştirdiğinizde aynı görünen adlara örnek vermesini isteyin. Deneme kopyasında filtreyi değiştirmeden önce yeni beklentiyi teste yazın. İki çözümün `iz`, `ığ`, `igdir` ve boş sorgu için ne döndürdüğünü karşılaştırın. İsterseniz [bir alt ajandan](https://antigravity.google/docs/subagents/) çakışabilecek adları araştırmasını isteyin. Dosyayı düzenleme işini tek ajana verin.

CLI'da [`/fork`](https://antigravity.google/docs/fork/) ile konuşmayı ayırdığınızda iki konuşma aynı dosyaları kullanmaya devam edebilir. İki düzenlemeyi aynı anda başlatmadan önce `git worktree list` çıktısına ve bulunduğunuz dizine bakın. İki kopyayı da tarayıcıda açacaksanız ikinci sunucuya farklı bir port verin.

## Başka bir cihazdan devam edin ve sonucu kontrol edin

[Remote Control](https://antigravity.google/docs/remote-control/) ile ilk bilgisayarı yönetirsiniz. O bilgisayarın açık ve internete bağlı kalması gerekir. [Remote Agents](https://antigravity.google/docs/remote-agents/) ile iş Google'ın yönettiği bir bulut ortamında çalışır. Hesabınıza açık kaynakları projeye ekleyip kurulumu orada kontrol edin. Buluttaki bir tarayıcıya `127.0.0.1` yazdığınızda o tarayıcı sunucuyu kendi çalıştığı ortamda arar.

İşi devrederken dalı ve commit'i, `node --test search.test.mjs` komutunu, altı testin geçmesi gerektiğini ve `igdir` için sonuç beklemediğimizi kaydederim. Projeniz yalnızca kendi bilgisayarınızdaysa buluttaki ajanın aynı deneyi yapabilmesi için dosyaların erişim izni verdiğiniz bir kopyasına ihtiyacı var.

Son kontrolüm arama kutusunu temizlemek. Üç şehir de ilk yazımı ve sırasıyla geri gelmeli. İlk iki başarısız test bize İzmir ve Iğdır'ın bulunamadığını söylemişti. Kutuyu temizleyerek bir şeyi daha sınadık. Kullanıcı sonuç bulamadığında sayfayı yenilemeden yeniden arama yapabiliyor.
