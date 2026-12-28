# GDP ile seçili Git değişikliklerini yayımlayın ve push işlemini doğrulayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/secili-git-degisikliklerini-yayinlamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/publish-selected-git-changes/](../../en/help/help-desktop-selective-git-publication.md)  
> **MCP `doc_id`:** `help-desktop-selective-git-publication` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Yama uygulama push değildir. Bağlı istemciden Git yayını ancak etkin yerel politika ve depo izinleri kapsamında yapılabilir; uzak push sonucu yayın kaydıyla doğrulanır.

---

## Değişikliği Inspect’te inceleyin

1. GDP Desktop veya [GDP Web](https://gdp.methe.tech) üzerinde hedef depo sekmesini seçin. Dahil edeceğiniz her dosya yolu için çalışma ağacındaki diff’i inceleyin. Seçilen bir yoldaki diğer düzenlemeler de o dosyanın güncel değişikliklerine dahildir.
2. İş akışınız bunu gerektiriyorsa önerilen yamayı yerelde uygulayın ve oluşan diff’i inceleyin. Yama uygulamak çalışma ağacını değiştirir. Yayınlama, kendi kapsamı, hassas dosya taraması ve politikası olan ayrı bir işlemdir.

## Yapay zekâ repo push işlemini hangi onayla yapabilir?

Yapay zekâ istemcisinin art arda araç çağırabilmesi yerel onay veya yetkiyi aşabileceği anlamına gelmez. Etkin politika otomasyonlu yayına izin veriyorsa ayrıca her işlem için manuel tıklama gerekmeyebilir; işlem kapsamı, politika ve uzak depo izni ayrı koşullardır.

1. Bağlı MCP istemcisinde aynı cihazı ve çalışma alanını seçin. Gelen yamayı yayımlarken bağlantı `probe_git_publication_admission` aracını sunuyorsa tam gelen yama kimliğini ve seçili yolları kullanın. Bu salt okunur Lane ve sahiplik kontrolüdür; eksiksiz Git ön kontrolü ya da yayın yetkisi değildir. Elle yapılan değişiklikler için yapay bir gelen yama kimliği oluşturmayın.
2. Push için güncel dalı, HEAD değerini, yapılandırılmış upstream’i ve staged değişiklikleri inceleyin. GDP kendi güvenilir yayın anlık görüntüsünü alır ve Git yazma işleminden önce yeniden doğrular. Dal, dosya veya politika değişikliği sonraki isteği etkileyebilir.

> Standart seçili commit’ler en fazla 40 dosya yolu kabul eder. İlk depo yayını (yeni depoda ilk commit) veya Hold My Beer politikası altında etkin yol sınırı 250 dosyaya kadar çıkar; bu sırada otomatik hassas dosya taraması kimlik bilgisi dosyalarını ve gizli anahtar kalıplarını engellemeye devam eder. `inspect_limits` aracını, çalışma alanı politikasını ve uzak Git izinlerini kontrol edin.

## Commit, commit ve push veya uzak depo başlatmayı seçin

GDP seçili yayın için geçici Git indeksi kullanır. İlgisiz staged yollar reddedilir; ilgisiz unstaged işler commit’in dışında kalır. Seçilen her dosyanın diff’ini bütünüyle inceleyin. İşlemin kabul edilmesi için başka birinin çalışmasını unstage etmeyin veya silmeyin.

1. İncelediğiniz dosya yollarıyla `request_git_publication` aracını kullanın. Yerel commit için `commit`, incelediğiniz uzak dala normal push ile göndermek için `commit_push` seçin. Dalın HEAD değeri veya uzak dal değiştiyse yeniden yayın istemeden önce diff’e bakıp ön kontrolü tekrarlayın.
2. Yeni başlatılmış bir yerel depoda henüz yapılandırılmış `origin` uzak deposu yoksa, yetkili iş akışları yalnızca açıkça amaçlandığında ve yerel politika izin verdiğinde `bootstrap_remote` seçeneğiyle konak aracılı özel bir GitHub deposu oluşturup push öncesinde `origin` bağlantısını kurabilir.

## Kayıtlı sonucu doğrulayın

1. İstek kimliğini saklayın. Kayıtlı durumu ve commit kimliğini `inspect_git_publication` ile okuyun. `commit_push` işlemini uzak depoya ulaşmış kabul etmek için `status` değerinin `completed`, `remote_confirmed` değerinin `true` ve `remote_head` değerinin `commit_head` ile aynı olduğunu doğrulayın. Yalnızca yerel `commit` işlemi uzak depo doğrulaması gerektirmez.
2. İstek başarısız olursa veya bağlantı kesilirse yeniden denemeden önce mevcut yayın kaydına ve dalın güncel durumuna bakın. Commit’in oluşup oluşmadığını ve uzak deponun bunu doğrulayıp doğrulamadığını kontrol edin.

`remote_head_changed` bildiriliyorsa tam upstream kurtarma bilgilerini okuyun. Başka bir çalışan yerel dalı zaten ilerletmiş olabilir. `sync_upstream` sunuluyorsa ve güvenli fast-forward mümkünse tam depoyu, dalı, uzak depoyu ve güncel yerel/uzak commit kimliklerini açıkça yetkilendirin. İşlem eski HEAD değerlerini, ayrışan geçmişi ve çakışan yerel işleri reddeder; stash, reset, commit, push veya force işlemi yapmaz. Senkronizasyondan sonra seçili dosyaları yeniden okuyup değişikliklerinizi doğrulayın ve yeni anlık görüntüyle yayın isteyin. Başka çalışan senkronizasyonu tamamlamışsa işlemi yinelemek yerine doğrulanmış güncel durumu kullanın.

Uzak depo doğrulaması, commit’in Git’e ulaştığını gösterir. CI’ın, dağıtımın veya canlı sitenin revizyonu kabul ettiğini kanıtlamaz. Gerçek hedefi ayrıca kontrol edin.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
