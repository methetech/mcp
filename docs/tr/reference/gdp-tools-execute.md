# GDP Araçları: YAMA KABULÜ VE TERMİNAL KONTROLLERİ (13 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-execute.md)  
> **MCP `doc_id`:** `gdp-tools-execute` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

YAMA KABULÜ VE TERMİNAL KONTROLLERİ grubundaki 13 GDP aracı: submit_patch, doctor_patch, submit_reviewer_reply, submit_suggested_checks, list_incoming_patches, list_suggested_checks, list_check_runs, read_check_run_output, await_gdp_cycle, inspect_operation, cancel_operation, list_activity_feed, inspect_restart_requirements.

---

GDP Tool Atlas grubu **YAMA KABULÜ VE TERMİNAL KONTROLLERİ** kapsamındaki **13 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## submit_patch

Eksiksiz bir birleşik diff yamasını ve yamaya özgü doğrulama komutlarını Patch Doctor ön kontrolünden geçirerek yerel inceleme kuyruğuna alır.

- **Politika Sınırı:** Gateway yalnızca ön kontrol yapar ve kuyruğa alır; uygulama yetkisi tamamen GDP Desktop yerel politikanızda kalır.
- **Girdiler:** Zorunlu: patch (birleşik diff). İsteğe bağlı: title, intent, verification_plan, base_file_fingerprints, base_agora_sequence, client_submission_id, repo_id.
- **Çıktılar:** Gelen yama kimliği, content_hash, Patch Doctor ön kontrol sonucu ve bağlı doğrulama kontrol kimlikleri.
- **İş Akışı Rolü:** Sohbetten kopyala-yapıştır yerine doğrulanmış ve idempotent yerel yama iletiminin temel yazma kapısı.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## doctor_patch

Birleşik diff yamasını kuyruğa almadan veya uygulamadan Patch Doctor ile sınayarak satır kayması veya bağlam uyuşmazlığını teşhis eder.

- **Politika Sınırı:** Sıfır yazma etkili kuru tanılamadır; kuyruğa kayıt eklemez veya diskte dosya değiştirmez.
- **Girdiler:** Zorunlu: patch. İsteğe bağlı: repo_id.
- **Çıktılar:** Dosya bazlı hunk tanısı, çakışan satırlar, onarım ipuçları ve temiz uygulanabilirlik kararı.
- **İş Akışı Rolü:** submit_patch ön kontrolü takıldığında veya yama reddedildiğinde bozuk blokları cerrahi olarak teşhis eder.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## submit_reviewer_reply

Context Export paketine gelen inceleme yanıtını ayrıştırır ve içindeki birleşik diff yamasını yerel Patch Intake kuyruğuna aktarır.

- **Politika Sınırı:** Algılanan diff bloklarını yalnızca yerel GDP Desktop incelemesine iletir; komut çalıştırmaz veya kendisi uygulamaz.
- **Girdiler:** Zorunlu: context_packet, reply_text. İsteğe bağlı: title, goal, state, limits, client_submission_id, repo_id.
- **Çıktılar:** Ayrıştırılan inceleme notu durumu ve geçerli diff bulunduysa oluşan yama kuyruğu kimliği.
- **İş Akışı Rolü:** İkinci görüş kod incelemelerini elle kopyalamaya gerek kalmadan doğrudan yerel Patch Intake’e bağlar.
- **Kullanım rehberi:** Inspect sonuçlarından devir notu hazırlayın (`help-proofloop-context-export`)

## submit_suggested_checks

Bağımsız terminal doğrulama komutlarını (argv dizileri halinde) sıralı veya paralel yürütme tercihiyle ve isteğe bağlı onaylı salt okunur kaynak depolarıyla yerel öneri kuyruğuna ekler.

- **Politika Sınırı:** Köprü yalnızca öneri kaydeder; yerel politika onayları ve izolasyonu uygular. Kaynak depo bağlantıları açıkça kapsamlandırılmış ve salt okunurdur; destekleyen düğüm gerekir, hedef yazılabilir kalır.
- **Girdiler:** Zorunlu: checks ({title, command[]} dizisi). Kontrol bazında read_only_repos (en fazla dört onaylı repo kimliği; destekleniyorsa @gdp-ro:<name|id> argv parametreleri). İsteğe bağlı: execution_mode, patch_id, run_after_apply, client_submission_id, repo_id.
- **Çıktılar:** Kuyruğa alınan kontrol öneri kimlikleri, doğrulanmış komut dizileri ve zamanlama alındı kaydı.
- **İş Akışı Rolü:** Yama göndermeden bağımsız derleme, tip kontrolü, linter veya test koşusu talep etmek için kullanılır.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## list_incoming_patches

GDP Desktop yerel inceleme kuyruğunda bekleyen yamaları ham yama metni taşımadan listeler.

- **Politika Sınırı:** Salt okunur kuyruk özetidir; ham diff içeriği dönmez veya inceleme durumunu değiştirmez.
- **Girdiler:** İsteğe bağlı: repo_id.
- **Çıktılar:** Gelen yama kimlikleri, başlıklar, onay durumları, içerik özetleri ve zaman damgaları.
- **İş Akışı Rolü:** Aynı depoda birden fazla bekleyen yama olduğunda kesin inceleme sırasını denetler.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## list_suggested_checks

Seçili depo için kuyruğa alınmış Auto-Terminal doğrulama önerilerini ayrıntılı listeler.

- **Politika Sınırı:** Kuyruktaki önerilerin salt okunur dökümüdür; onay vermez veya terminal çalıştırmaz.
- **Girdiler:** İsteğe bağlı: repo_id.
- **Çıktılar:** Öneri kimlikleri, komut başlıkları, çalışma durumları ve bağlı yama referansları.
- **İş Akışı Rolü:** Bekleme veya atlanan kontrol teşhisi öncesi tekil kontrol önerilerini inceler.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## list_check_runs

Çalıştırılan Auto-Terminal koşularını gizlilik maskeli çıktı önizlemeleri, aktif dal, HEAD ve kuyruk sayılarıyla listeler.

- **Politika Sınırı:** Salt okunur çalıştırma geçmişidir; gizli veriler yerelde maskelenir ve yeni komut başlatılmaz.
- **Girdiler:** İsteğe bağlı: repo_id.
- **Çıktılar:** Koşu kimlikleri, çıkış kodları, maskeli çıktı önizlemeleri, Git dalı/HEAD ve kuyruk sayaçları.
- **İş Akışı Rolü:** Derleme/test sonuçlarını ve kuyruk sağlığını tek çağrıda kontrol eden ana durum ekranı.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## read_check_run_output

Yerelde tamamlanmış tek bir Auto-Terminal koşusunun tam stdout, stderr, çıkış kodu ve süre kayıtlarını okur.

- **Politika Sınırı:** GDP gizlilik maskelemesi ve bayt sınırlarıyla salt okunur çıktı okur; komutu yeniden çalıştırmaz.
- **Girdiler:** İsteğe bağlı: run_id, check_id, repo_id.
- **Çıktılar:** Tam stdout/stderr akışları, çıkış kodu, çalışma süresi ve koşu üst verisi.
- **İş Akışı Rolü:** Bir kontrol başarısız olduğunda kesin derleyici hatasına veya yığın izine inmek için kullanılır.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## await_gdp_cycle

Kuyruktaki bir yama, kontrol grubu veya yerel inceleme döngüsünün ilerlemesini en fazla 20 saniye boyunca bekler.

- **Politika Sınırı:** Kesinlikle salt okunur beklemedir; otomatik onay vermez, yeniden göndermez veya ilgisiz olaylardan sonuç çıkarmaz.
- **Girdiler:** İsteğe bağlı: check_ids, check_id, after_incoming_id, after_run_id, after_suggestion_id, after_agora_sequence.
- **Çıktılar:** Güncel yaşam döngüsü durumu (in_progress, completed, rejected, timed_out) ve önerilen next_tool_call.
- **İş Akışı Rolü:** submit_patch veya submit_suggested_checks sonrasında gereksiz tekrar yoklamalarının yerini alır.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## inspect_operation

Tipli tek bir GDP işlem kimliğinin kalıcı günlük durumunu ve zaman çizelgesi olaylarını okur.

- **Politika Sınırı:** Salt okunur günlük sorgusudur; inceleme işlemi hiçbir zaman tekrar, iptal veya değişiklik tetiklemez.
- **Girdiler:** Zorunlu: operation_id. İsteğe bağlı: max_events, node_id, repo_id.
- **Çıktılar:** Yetkili işlem durumu, sıralı günlük olayları, bağlı alındı kayıtları ve nihai sonuç.
- **İş Akışı Rolü:** Doğrulama ve kurtarma kararlarını makine tarafından kaydedilmiş gerçek işlem günlüğüne dayandırır.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## cancel_operation

Desteklenen bekleyen bir yama önerisi veya kuyruktaki kontrol için güvenli iptal ya da manuel inceleme kilidi talep eder.

- **Politika Sınırı:** Kapalı-hata kuralıyla çalışır; önceki kanıtları korur, çalışan veya tamamlanmış işlemleri asla değiştirmez.
- **Girdiler:** Zorunlu: operation_id. İsteğe bağlı: reason, repo_id.
- **Çıktılar:** İptal/engelleme kararı, korunan işlem durumu ve denetim alındı kaydı.
- **İş Akışı Rolü:** Yenisi gönderilmeden önce geçersiz kalmış yama önerilerini veya eski kontrolleri temiz biçimde durdurur.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## list_activity_feed

Aktif depo için GDP Desktop köprüsündeki son operasyonel olay akışını listeler.

- **Politika Sınırı:** Salt okunur operasyonel olay akışıdır; komut çalıştırmaz veya depo dosyalarını değiştirmez.
- **Girdiler:** İsteğe bağlı: repo_id.
- **Çıktılar:** Yama alımı, uygulama sonuçları ve kontrol bitişlerini içeren zaman sıralı köprü olayları.
- **İş Akışı Rolü:** Son yerel köprü hareketlerine dair hızlı ve yüksek düzeyli operasyonel görünürlük sağlar.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)

## inspect_restart_requirements

Değişen depo yollarını yeniden başlatma, yeniden bağlanma veya önbellek temizleme gereksinimleri açısından sınıflandırır.

- **Politika Sınırı:** Danışman nitelikte salt okunur sınıflandırıcıdır; uygulamayı yeniden başlatmaz veya önbellek silmez.
- **Girdiler:** Zorunlu: changed_paths (değişen dosya yolları dizisi).
- **Çıktılar:** Dosya bazlı yaşam döngüsü gereksinimleri ve içeriksiz çalışma zamanı tazelik sayaçları.
- **İş Akışı Rolü:** Değiştirilen yapılandırma veya çalışma zamanı dosyalarının test öncesi yeniden başlatma gerektirip gerektirmediğini bildirir.
- **Kullanım rehberi:** GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin (`help-operation-tracking-and-restart`)
