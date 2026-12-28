# Inspect’te doğrulama kontrollerini çalıştırın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/testleri-ve-kontrolleri-calistirma/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/run-tests-and-checks/](../../en/help/help-run-checks.md)  
> **MCP `doc_id`:** `help-run-checks` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Run yazdığınız komutu, Run All ise seçili depodaki bekleyen önerilen kontrolleri çalıştırır. Hem Desktop Inspect hem GDP Web canlı kontrol çıktısı akıtır ve diff incelemesinin yerini tutmaz.

---

## Komut çalıştırın veya bekleyen kontrolleri inceleyin

1. Windows GDP Desktop’ta veya **[GDP Web](https://gdp.methe.tech)** üzerinde (macOS, Linux ve uzaktan çalışma için temel yüzey) **Inspect** sayfasını açın, hedef depoyu seçin ve terminal panelini açın.
2. Elle bir kontrol için `git diff --check` gibi bir komut yazıp **Run** seçeneğini kullanın.
3. Yapay zekâ istemcisinden gelen öneriler için seçili deponun bekleyen listesini inceleyin—kayıtları doğrudan Desktop veya GDP Web üzerinden onaylayıp reddedebilirsiniz—ve hazır olduğunuzda **Run All** kullanın.

> **Run** için komut alanı boş olmamalıdır. **Run All** seçili depodaki bekleyen önerilen kontrolleri yürütür; elle komut giriş alanındaki metni çalıştırmaz.

## Canlı akan çıktıyı ve tam kontrol kanıtını okuyun

1. Uzun süren kontroller çalışırken çıktıyı canlı olarak Inspect ve GDP Web terminallerine akıtır; komut başına zaman aşımı, depo içi göreli çalışma dizini (`cwd`) ve tekrarlı derlemeleri hızlandıran kalıcı depo önbellekleri desteklenir.
2. Sonuçta tam depoyu, komutu, çıkış kodunu ve sandbox arka ucunu kontrol edin. `0` çıkış kodu komutun kendi denetimlerinden geçtiğini gösterir (boş stdout bile başarı olabilir). Sıfırdan farklı bir çıkış kodu veya politika engeli varsa yeniden denemeden önce nedeni okuyun.
3. Sınırlı kontroller içinde başlatılan yerel önizleme sunucularında portun anında açıldığını varsaymak yerine bildirilen loopback `service_ready` sinyalini bekleyin. Kod değişikliklerini her zaman **Diff Preview** içinde ayrıca doğrulayın; geçen bir kontrol yalnızca kendi test ettiği kapsamı kanıtlar.

Bağlı bir MCP istemcisi `submit_suggested_checks` gönderdiğinde ilgili kontrolleri tek `checks` dizisinde toplayın—bağımlı adımlar için sıralı fail-fast, bağımsız ve izinli adımlar için düğümün eşzamanlılık, dizin ve servis politikası içinde isteğe bağlı `execution_mode: "parallel_lanes"` kullanın. Dönen tam kontrol kimliklerini saklayın, `await_gdp_cycle` ile sonuçların netleşmesini bekleyin, kayıtlı stdout/stderr ve yürütme verilerini `read_check_run_output` ile okuyun ve takılan bir komutu veya tüm lane’i temiz biçimde durdurmak için `cancel_operation` (veya Inspect/GDP Web iptal düğmesi) kullanın. Bir grubun tamamlanması ya da başka bir kontrolün geçmesi; engellenen, atlanan veya iptal edilen bir kontrolün geçtiğini kanıtlamaz.

## Onaylı salt okunur kaynak depoları kullanın

Bir derleme tek seçili depoda çalışırken açıkça belirlenmiş kaynak depoları okuyabilir. `supports_read_only_repos` bildiriliyor ve canlı `submit_suggested_checks` şeması `checks[].read_only_repos` alanını sunuyorsa en fazla dört onaylı kaynak `repo_id` değerini ekleyin; her kaynak kökünü `@gdp-ro:shared-library` gibi ayrı argv parametresiyle iletin. Yalnızca hedef depo yazılabilir; çıktı yollarını hedef depoya göre belirtin. Kayıtlı kardeş depo kendiliğinden okunabilir olmaz; bu seçenek yama/Git yetkisi devretmez veya PSEC’i devre dışı bırakmaz. Gerçek komut kaydını ve çıkış kodunu doğrulayın.

Örneğin `command: ["node", "scripts/build.mjs", "--source", "@gdp-ro:shared-library", "--out", ".tmp/preview"]` ve `read_only_repos: ["<onaylı kaynak repo_id>"]` kullanan bir kontrol hâlâ tek hedef depoda tek kontroldür. Derleme betiği kaynak kökü parametresini desteklemelidir.

## Kontrollerin otomatik çalışıp çalışmayacağını seçin

Tek seferlik komutlar için **Run** kullanın. **Always Run** mevcut komutu veya seçili kontrolü hemen çalıştırır ve yalnızca başarılı yürütme ile politika doğrulamasından sonra çıkarılan komut başlangıcını **Global Allowed Commands** listesine ekler. Bu liste cihaza özeldir ve tek başına bir depoya Auto-Run izni vermez. Gözetimsiz çalıştırmayı açmadan önce komut başlangıcını ve deponun **Auto-Run** düğmesini inceleyin.

> Görünür terminal alanını temizlemek (`Ctrl+L`) çalışan işleri iptal etmez veya bekleyen kontrolleri silmez.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- GDP Desktop Terminal Kokpiti (`Ctrl+3`), Windows PSEC altında Ana ve Yardımcı hatlarda canlı komut çıktısı akıtır — GDP Web’deki canlı Terminal Kokpiti karşılığı için sağa kaydırın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Mac’inizde Seatbelt korumalı canlı denetimleri izlemek, bekleyen komutları onaylamak ve çıkış kodlarıyla tam standart çıktı ve hata (stdout/stderr) kanıtlarını okumak için GDP Web **Terminal**’i açın.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux makinenizdeki `bubblewrap` korumalı test koşularını canlı izlemek, bekleyen önerilen denetimleri onaylamak ve doğrulama kanıtlarını görmek için GDP Web **Terminal**’i açın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
