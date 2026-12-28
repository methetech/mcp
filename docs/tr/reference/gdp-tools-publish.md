# GDP Araçları: GİT YAYINI VE YAYIN AKIŞI (9 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-publish.md)  
> **MCP `doc_id`:** `gdp-tools-publish` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

GİT YAYINI VE YAYIN AKIŞI grubundaki 9 GDP aracı: probe_git_publication_admission, request_git_publication, inspect_git_publication, sync_upstream, inspect_newsroom, compose_newsroom_draft, inspect_wire, compose_wire_story, record_wire_story.

---

GDP Tool Atlas grubu **GİT YAYINI VE YAYIN AKIŞI** kapsamındaki **9 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## probe_git_publication_admission

Kimliği doğrulanmış çalışma alanı eşleşmesini, gelen yama sahipliğini ve çalışma hattı yayın hazırlığını salt okunur ön kontrolden geçirir.

- **Politika Sınırı:** Salt okunur kabul ön kontrolüdür; stage yapmaz, yayın kuyruklamaz veya Git yazma yetkisi vermez.
- **Girdiler:** Zorunlu: paths, incoming_id. İsteğe bağlı: repo_id.
- **Çıktılar:** Git yayını talebi öncesinde sınırlı hazırlık bayrakları ve varsa kesin kabul engelleri.
- **İş Akışı Rolü:** Kalıcı Git yayın talebi oluşturmadan önce yayın uygunluğunu sıfır riskle doğrular.
- **Kullanım rehberi:** GDP ile seçili Git değişikliklerini yayımlayın ve push işlemini doğrulayın (`help-desktop-selective-git-publication`)

## request_git_publication

Kesin seçili dosya yolları için yerel HEAD, dal, upstream ve dosya SHA kanıtlarıyla birlikte kalıcı bir Git yayın talebi oluşturur.

- **Politika Sınırı:** İlgisiz staged dosyalar varsa reddeder; asla kendi başına commit veya push atmaz, yürütme yetkisi GDP Desktop’ta kalır.
- **Girdiler:** Zorunlu: paths. İsteğe bağlı: action, title, incoming_id, client_submission_id, repo_id.
- **Çıktılar:** Kalıcı gpr_* yayın talebi kimliği, sabitlenmiş HEAD/dosya SHA anlık görüntüsü ve yerel onay durumu.
- **İş Akışı Rolü:** Doğrulanmış kod değişikliklerini açık ve denetlenebilir Git commit/push yayınından net biçimde ayırır.
- **Kullanım rehberi:** GDP ile seçili Git değişikliklerini yayımlayın ve push işlemini doğrulayın (`help-desktop-selective-git-publication`)

## inspect_git_publication

Belirli bir gpr_* Git yayın talebinin güncel durumunu ve kanıt özetini gizlilik korumalı olarak okur.

- **Politika Sınırı:** Ham yama baytları ve gizli özetler hariç salt okunur durum okur; tekrar, commit veya push çalıştırmaz.
- **Girdiler:** Zorunlu: request_id (gpr_* kimliği).
- **Çıktılar:** Yayın yaşam döngüsü durumu, commit/push sonuç üst verisi ve kayma varsa upstream kurtarma bilgisi.
- **İş Akışı Rolü:** Talep edilen Git yayınının onaylanıp yayınlandığını veya upstream senkronu beklediğini doğrular.
- **Kullanım rehberi:** GDP ile seçili Git değişikliklerini yayımlayın ve push işlemini doğrulayın (`help-desktop-selective-git-publication`)

## sync_upstream

Yayın ön kontrolü uzak dalda ilerleme tespit ettiğinde yetkili yerel depoyu yapılandırılmış upstream dalına güvenli fast-forward eder.

- **Politika Sınırı:** Açık kullanıcı onayı ile kesin yerel/uzak commit kimlikleri gerektirir; ayrışma veya çakışmada durur, asla force/reset/stash yapmaz.
- **Girdiler:** Zorunlu: node_id, repo_id, target_branch, remote, expected_head, expected_remote_head, confirm_upstream_sync, client_submission_id.
- **Çıktılar:** Güncel yerel HEAD ve doğrulama bilgisini içeren fast-forward senkronizasyon alındısı.
- **İş Akışı Rolü:** Uzak dal kaymasından güvenle çıkıp doğrulanmış işi yeniden kontrol ederek yayınlamayı sağlar.
- **Kullanım rehberi:** GDP ile seçili Git değişikliklerini yayımlayın ve push işlemini doğrulayın (`help-desktop-selective-git-publication`)

## inspect_newsroom

Kalıcı çalışma alanı Chronicle kayıtlarından kanıt bağlantılı sürüm ve ürün haberi adaylarını sınıflandırır.

- **Politika Sınırı:** Deterministik salt okunur editoryal özet üretir; dışarıya yayın yapmaz veya taslak kaydetmez.
- **Girdiler:** İsteğe bağlı: after_sequence, audience, candidate_limit, min_score, story_max_bytes, repo_id.
- **Çıktılar:** Yayın hazırlık durumu, iddia kapsamı, uyarılar ve önerilen kanallarla sıralı aday kimlikleri.
- **İş Akışı Rolü:** Sürüm notları veya duyurulara uygun doğrulanmış mühendislik kilometre taşlarını listeler.
- **Kullanım rehberi:** Newsroom ve Wire ile kanıta dayalı yayın notları hazırlayın (`help-evidence-based-release-drafts`)

## compose_newsroom_draft

Newsroom içindeki tek bir adayı dahili Wire, sürüm notları, X veya LinkedIn için kanıta bağlı taslak metne dönüştürür.

- **Politika Sınırı:** Salt okunur taslak üretir; kamu kanallarında kanıt hazır değilse kapalı hata verir, dışarıya yayın yapmaz.
- **Girdiler:** Zorunlu: candidate_id, channel. İsteğe bağlı: language, max_chars, after_sequence, story_max_bytes.
- **Çıktılar:** İlgili adayın kesin kanıtlarına dayalı, kanal biçimine uygun taslak metin.
- **İş Akışı Rolü:** Doğrulanmış teknik kilometre taşlarını abartmadan doğru sürüm notu taslaklarına çevirir.
- **Kullanım rehberi:** Newsroom ve Wire ile kanıta dayalı yayın notları hazırlayın (`help-evidence-based-release-drafts`)

## inspect_wire

Dahili çalışma alanı Wire akışında kayıtlı kanıt bağlantılı ürün gelişmelerini okur.

- **Politika Sınırı:** Yalnızca sunum amaçlı okumadır; kanıt üretmez, hikaye değiştirmez veya dış yayın başlatmaz.
- **Girdiler:** İsteğe bağlı: after_sequence, audience, language, story_limit, story_max_bytes, repo_id.
- **Çıktılar:** Bağlı kanıt kesinliği ve kapsamıyla sıralı dahili Wire kayıtları.
- **İş Akışı Rolü:** Değişiklik günlüğü veya ekip özeti hazırlamadan önce kayıtlı kilometre taşlarını inceler.
- **Kullanım rehberi:** Newsroom ve Wire ile kanıta dayalı yayın notları hazırlayın (`help-evidence-based-release-drafts`)

## compose_wire_story

Wire üzerindeki belirli bir kaydı seçilen biçime uygun, okunaklı özet taslağına dönüştürür.

- **Politika Sınırı:** Salt okunur biçimlendiricidir; kanıtsız kamu çıktısını engeller, hiçbir şey kaydetmez veya yayınlamaz.
- **Girdiler:** Zorunlu: story_id, format_name. İsteğe bağlı: language, max_chars, after_sequence, story_max_bytes.
- **Çıktılar:** Bağlı kanıt sınırlarıyla biçimlendirilmiş okunaklı özet taslağı.
- **İş Akışı Rolü:** Dahili mühendislik gelişmelerini temiz sürüm özetlerine uyarlar.
- **Kullanım rehberi:** Newsroom ve Wire ile kanıta dayalı yayın notları hazırlayın (`help-evidence-based-release-drafts`)

## record_wire_story

Güncel bir Newsroom adayı için hazırlanan özet metni özel dahili Wire günlüğüne kaydeder.

- **Politika Sınırı:** Yalnızca özel dahili Wire günlüğüne yazar; kesinlik ve kapsam bilgisini GDP kendisi doldurur, dışarıya yayınlamaz.
- **Girdiler:** Zorunlu: candidate_id, headline, plain_summary. İsteğe bağlı: hook, why_it_matters, next_action, language, writer_label, idempotency_key.
- **Çıktılar:** GDP tarafından eklenen kanıt kesinliğiyle birlikte dahili Wire kayıt kimliği.
- **İş Akışı Rolü:** Canlıya alınan bir mühendislik dalgasının sonunda doğrulanmış özet kaydı düşer.
- **Kullanım rehberi:** Newsroom ve Wire ile kanıta dayalı yayın notları hazırlayın (`help-evidence-based-release-drafts`)
