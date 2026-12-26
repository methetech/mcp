# GDP Desktop’ta reddedilen yamayı düzeltin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/patch-reddedildi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/patch-was-rejected/](../../en/help/help-patch-rejected.md)  
> **MCP `doc_id`:** `help-patch-rejected` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Diff’in mi düzeltilmesi gerektiğini yoksa sorunun bağlantıda mı olduğunu Patch Doctor sonucundan veya durum çubuğundan anlayın.

---

## Reddin nedenini bağlamıyla okuyun

1. Inspect’te hedef depoyu seçin. Durum çubuğundaki hatayı veya bildirilen ön kontrol sonucunu okuyun.
2. Fark metni elinizdeyse Yama Girişi (Patch Input) alanında açın. Uygula (Apply) seçeneğini kullanmadan önce yerel Windows arayüzünde Yama Girişi’ne sağ tıklayıp Patch Doctor Ön Denetimi (Run Patch Doctor / Preflight Check) seçeneğini çalıştırın ve tanılama raporunu inceleyin. Patch Doctor yalnızca geçerli Yama Girişi içeriğini okur; depo dosyalarına yazmaz.

> Gelen bir yamayı bilerek reddettiyseniz önce yeni bir öneri isteyip istemediğinize karar verin.

## Dosyaları yenileyin ve diff’i düzeltin

1. Yamanın bir bölümü dosyayla eşleşmiyorsa hedef depodaki güncel dosyayı inceleyin. O sürüme göre yeni bir diff isteyin veya yamayı kendiniz düzeltin.
2. Diff’in beklediğiniz dosyaları gösterdiğini kontrol edin. Düzeltilmiş diff’i Patch Doctor ile inceleyip uygulamadan önce raporu okuyun. Hata geçersiz dosya yolu veya bir politika kuralıyla ilgiliyse aynı yamayı yeniden denemeden önce o nedeni çözün.

Uyumlu MCP istemcisinden yama gönderirken submit_patch olağan Patch Doctor ön kontrolünü içerir. Ayrı Patch Doctor kontrolü bağımsız teşhis veya başarısız ön kontrol için yararlıdır; her gönderimden önce zorunlu ek çağrı değildir.

held_stale_file_fingerprint ya da CONCURRENT_MODIFICATION sonucu, verilen temel dosya kanıtının diskteki güncel durumla eşleşmediğini belirtir. Etkilenen tam dosyaları yeniden okuyun, depoyu ve tam dosya SHA-256 değerini doğrulayın; düzeltilmiş diff’i hazırlamadan önce son düzenlemeleri uzlaştırın. Kısaltılmış veya maskelenmiş önizleme tam kaynak dosyası değildir. Tahmin edilen parmak izi kullanmayın veya başka çalışanın düzenlemelerinin üzerine yazmayın. Gelen yama kimliği zaten varsa yeni yama göndermeden önce o kaydın durumunu netleştirin.

## Teslim edilemeyen diff’i Patch Input’ta açın

1. Bağlantı geçerli bir diff’i teslim edemediyse önce önceki denemenin kuyruğa ulaşıp ulaşmadığını ve dosyaları değiştirip değiştirmediğini kontrol edin.
2. Diff’i Patch Input’a yapıştırın veya Browse’u kullanın. Yamayı yerelde inceleyip ön kontrolden geçirin. Patch Input’tan uygularken de yerel kontroller geçerlidir.

> **Yüzey:** `desktop` · **Kategori:** `troubleshooting` · **Kaynak Doğrulama:** 2026-12-07
