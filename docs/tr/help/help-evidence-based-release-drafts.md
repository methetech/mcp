# Newsroom ve Wire ile kanıta dayalı yayın notları hazırlayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/kanita-dayali-yayin-taslaklari-hazirlama/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/prepare-evidence-based-release-drafts/](../../en/help/help-evidence-based-release-drafts.md)  
> **MCP `doc_id`:** `help-evidence-based-release-drafts` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Chronicle kaynaklı adayları sınıflandırın, yalnızca kanıtla desteklenen iddiaları taslaklaştırın; özel sunum kayıtlarını dış yayından ayırın.

---

## Kanıtı ve kamusal hazırlığı inceleyin

Sunulduğu ve yürütmeye uygun olduğu yerde `inspect_newsroom` kalıcı Agora Chronicle’dan adayları sınıflandırır; iddia kapsamı, kamusal hazırlık, uyarılar ve önerilen biçimleri bildirir. Bu salt okunur editoryal görünümdür; yeni kanıt veya son pazarlama metni değildir. Bu adaylardan türetilen okunabilir sunum hikâyeleri için `inspect_wire` kullanın. İki araç da dış yayın onayı vermez.

## Sınırlı taslak oluşturun

Newsroom’un güncel kesin aday kimliğiyle `compose_newsroom_draft`, kesin hikâye kimliğiyle `compose_wire_story` kullanın. Desteklenen biçimler iç sunumu ve kamusal hazırlık denetimine bağlı olarak X, LinkedIn veya yayın notlarını kapsar. Kanıt kamusal yayına hazır değilse genel biçimler engellenir. Taslak çağrıları model çağırmaz, taslağı kaydetmez veya dışarı göndermez; kayıtlı yayın durumuna dayalı sınırlı metin üretir. Yerelde uygulanmış yamayı yayımlanmış özellik gibi sunmayın.

## Yalnızca açıkça istendiğinde kaydedin

`record_wire_story` kesin güncel aday için özgün yapay zekâ sunum metnini özel iç Wire sunum defterine kaydedebilir. GDP aday kimliğini, kesinliğini, kapsamını ve kamusal hazırlığını kanıttan yeniden belirler. Çağıranın ifadeleri bu olguları yükseltemez. Bu ayrı metaveri yazımıdır; Agora gönderisi, depo düzenlemesi, onay, zamanlama veya dış yayın değildir. Taslağı inceleyin, özel ayrıntıları çıkarın ve herkese açık kullanımdan önce ayrı yayın yetkisi alın.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
