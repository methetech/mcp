# GDP ile GitHub

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/microsoft/github  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/microsoft/github](../../en/integrations/gdp-with-microsoft-github.md)  
> **MCP `doc_id`:** `gdp-with-microsoft-github` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Yamayı ve testleri inceleyin, yayımlanacak dosyaları seçin ve GitHub dalına hangi commit’in ulaştığını doğrulayın. Desteklenen cihazlarda yeni yerel depo için özel bir GitHub deposu da oluşturabilirsiniz.

---

**Depo yayını** — Yamayı ve testleri inceleyin, yayımlanacak dosyaları seçin ve GitHub dalına hangi commit’in ulaştığını doğrulayın. Desteklenen cihazlarda yeni yerel depo için özel bir GitHub deposu da oluşturabilirsiniz.

## Teknik Bağlantı Özeti

- **Yön:** GDP Node → GitHub uzak deposu
- **Kanal:** `Git`
- **Kimlik Doğrulama:** Yerel Git kimlik bilgileri ve depo erişimi
- **Yerel Yetki:** Depo politikası ve yayın yetkisi
- **Anahtar GDP Araçları:** `probe_git_publication_admission`, `request_git_publication`, `inspect_git_publication`
- **GitHub belgeleri:** https://docs.github.com/en/get-started/git-basics/managing-remote-repositories (Aşağıdaki GDP akışı onaylı yerel deponuzdan başlar.)

## Nasıl Çalışır?

### 1. Değişiklikleri inceleyin

Yerel deponun diff’ini ve bağımsız test sonuçlarını okuyun.

### 2. Yayın kapsamını seçin

Tam dosya yollarını veya uygulanmış GDP yamasını belirtin, ardından dalı ve uzak depoyu kontrol edin.

### 3. İşleme yetki verin

İncelediğiniz dosya yollarına ve hedefe karşılık gelen yayın isteğini kullanın.

### 4. Uzak dalın HEAD’ini doğrulayın

Yayın kaydını okuyun ve doğrulanan uzak commit’i istediğiniz commit ile karşılaştırın.

## Adım Adım Kurulum

### 1. 1. Depoyu GDP’de açın

Tam yerel depoyu seçin. Dalı ve yapılandırılmış uzak depoyu doğrulayın.

### 2. 2. GitHub erişiminizi doğrulayın

Yerel ortamın hedef uzak depoya erişebildiğini doğrulayın. Yeni uzak depo için seçili GDP Node’un GitHub depo oluşturmayı desteklediğini kontrol edin.

### 3. 3. Yayını gözden geçirin

Diff’i ve test kayıtlarını okuyun. GDP’ye incelenen dosya listesini veya uygulanmış yama kimliğini verin ve yayına izin vermeden önce tam hedefi doğrulayın.

## Örnek Başlangıç İstemleri

- **Yayın hazırlığını kontrol et:** "[depo] için [dosya yolları] değişikliklerini incele ve [uzak depo] üzerindeki [dal] için yayın hazırlığını kontrol et. Kapsamı göster ve değişiklik yapma."
- **Yayımlanan commit’i doğrula:** "[kimlik] GDP yayın kaydını incele. Beklenen commit’i doğrulanan uzak dal HEAD’iyle karşılaştır ve kanıtı göster."

## Araçlar Arası Devir (Handoff) Senaryoları

### Yamayı hazırlayın ve test edin
- **Akış:** Codex → GDP yaması ve testler → GitHub
- Depo çalışmasını Codex ile yapın, ardından yayımlamadan önce GDP yamasını ve testleri inceleyin.

### Git’e bağlı Pages yayınını takip edin
- **Akış:** GitHub commit’i → Pages yayını → Doğrula
- Git’e bağlı bir Pages projesinde uzak commit’i doğruladıktan sonra yayını ve hizmet veren URL’yi kontrol edin.

## Yerel Güvenlik ve Yetki Sınırları

- Git kimlik bilgileri ve yayın kararları yerel GDP politikasına ve GitHub depo izinlerine tabidir.
- Doğrulanan uzak commit, hangi değişikliğin gönderildiğini gösterir. Yayın ve CI durumu ilgili sistemlerden ayrıca kontrol edilebilir.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Microsoft ile resmî bir ortaklığı yoktur.

## Sıkça Sorulan Sorular

GDP ile GitHub yayınında inceleme ve doğrulama.

### Yalnızca birkaç dosyayı yayımlayabilir miyim?

Evet. Tam depo içi dosya yollarını veya uygulanmış GDP yamasının kimliğini vererek seçili yayın isteyin.

### GDP bir GitHub deposu oluşturabilir mi?

Desteklenen cihaz, origin uzak deposu yoksa bir uzak depo oluşturabilir. İşlem yerel yetki gerektirir ve varsayılan olarak özel GitHub deposu oluşturur.

### Daha önce yaptığım bir commit’i yayımlayabilir miyim?

Evet. Mevcut commit’i yayımlama isteğinde hedef dalı, uzak depoyu ve beklenen tam commit SHA’sını verin.

### Push’un GitHub’a ulaştığını nasıl anlarım?

Yayın kaydını inceleyin ve doğrulanan uzak HEAD’i beklenen commit ile karşılaştırın.

### İstek zaman aşımına uğrarsa ne yapayım?

Yeni istek oluşturmadan önce mevcut yayın kaydını ve uzak dalın güncel HEAD’ini kontrol edin.
