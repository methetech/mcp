# GDP Araçları: DOĞRULAMA, KANIT VE KURTARMA (10 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-proof.md)  
> **MCP `doc_id`:** `gdp-tools-proof` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

DOĞRULAMA, KANIT VE KURTARMA grubundaki 10 GDP aracı: build_proof_obligations, verify_operation, verify_claim, prove_patch, audit_evidence_gaps, evidence_diff, semantic_idempotency_check, inspect_uncertainty, build_recovery_plan, rehearse_failure.

---

GDP Tool Atlas grubu **DOĞRULAMA, KANIT VE KURTARMA** kapsamındaki **10 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## build_proof_obligations

Kesin bir GDP işlem kimliği için kabul ölçütlerini değiştirilemez schema-v2 kanıt sözleşmesi olarak dondurur.

- **Politika Sınırı:** Salt okunur sözleşme üreticisidir; neyin kanıtlanması gerektiğini tanımlar ama kendisi doğrulama veya yazma yapmaz.
- **Girdiler:** Zorunlu: operation_id, criteria. İsteğe bağlı: repo_id.
- **Çıktılar:** verify_operation ile denetlenmek üzere işlem kimliğine bağlanmış dondurulmuş proof_contract nesnesi.
- **İş Akışı Rolü:** Görevi kapatmadan önce sözlü beklentileri makinece denetlenebilir kanıt yükümlülüklerine çevirir.
- **Kullanım rehberi:** İşlemleri, yama kanıtlarını ve yapılandırılmış iddiaları doğrulayın (`help-operation-proof-contracts`)

## verify_operation

Dondurulmuş bir kanıt sözleşmesini yalnızca GDP’nin kendi yerel günlük kanıtlarına göre değerlendirir.

- **Politika Sınırı:** Salt okunur bağımsız doğrulayıcıdır; çağırıcının kendi beyanını kanıt saymaz ve hiçbir işlemi değiştirmez.
- **Girdiler:** Zorunlu: proof_contract. İsteğe bağlı: repo_id.
- **Çıktılar:** Kriter bazlı günlük kanıt referanslarıyla birlikte geçti/kaldı/belirsiz doğrulama kararı.
- **İş Akışı Rolü:** Gönderilen işlemin gerçekten tamamlandığını ve kabul sözleşmesini sağladığını kanıtlar.
- **Kullanım rehberi:** İşlemleri, yama kanıtlarını ve yapılandırılmış iddiaları doğrulayın (`help-operation-proof-contracts`)

## verify_claim

Yapılandırılmış bir durum iddiasının kanıtını doğrudan GDP’nin kendi işlem veya yama kayıtlarından yeniden türetir.

- **Politika Sınırı:** Salt okunur kanıt değerlendiricisidir; ajan anlatımı veya güven skoru asla yetkili kanıt kabul edilmez.
- **Girdiler:** Zorunlu: claim (yapılandırılmış iddia nesnesi). İsteğe bağlı: repo_id.
- **Çıktılar:** Kesin GDP kanıt kayıtlarına bağlı doğrulanmış, çelişkili veya doğrulanmamış iddia sonucu.
- **İş Akışı Rolü:** "Testler geçti" veya "yama uygulandı" gibi kritik iddiaları raporlamadan önce makine gerçeğiyle sınar.
- **Kullanım rehberi:** İşlemleri, yama kanıtlarını ve yapılandırılmış iddiaları doğrulayın (`help-operation-proof-contracts`)

## prove_patch

Belirli bir yamayı kalıcı GDP tam uygulama alındıları ve özet-bağlı doğrulama kayıtlarıyla sınıflandırır.

- **Politika Sınırı:** Salt okunur yama denetçisidir; yamanın kuyrukta görünmesi asla uygulama veya başarı kanıtı sayılmaz.
- **Girdiler:** Zorunlu: incoming_id, content_hash. İsteğe bağlı: repo_id.
- **Çıktılar:** content_hash ile bağlı yama kanıt sınıfı (uygulandı/doğrulandı/bekliyor/reddedildi).
- **İş Akışı Rolü:** Belirli bir yama özetinin diske temiz uygulandığını ve sonrası kontrolleri geçtiğini kanıtlar.
- **Kullanım rehberi:** İşlemleri, yama kanıtlarını ve yapılandırılmış iddiaları doğrulayın (`help-operation-proof-contracts`)

## audit_evidence_gaps

Yapılandırılmış bir iddia için hangi GDP kanıtlarının hâlâ eksik, bayat, çelişkili veya doğrulanamaz olduğunu denetler.

- **Politika Sınırı:** Salt okunur boşluk analizcisidir; eksik kanıtı sahte başarı ya da başarısızlık gibi uydurmaz, açıkça raporlar.
- **Girdiler:** Zorunlu: claim. İsteğe bağlı: repo_id.
- **Çıktılar:** Eksik, bayat veya çelişen kanıt maddeleri listesi ve her boşluğu kapatacak doğrulama önerileri.
- **İş Akışı Rolü:** Kapanış veya Git yayını öncesinde gözden kaçan kanıt eksiklerini açığa çıkarır.
- **Kullanım rehberi:** İşlemleri, yama kanıtlarını ve yapılandırılmış iddiaları doğrulayın (`help-operation-proof-contracts`)

## evidence_diff

Kaydedilmiş kanonik bir kanıt tabanını aynı sözleşme için yeniden türetilen güncel GDP kanıtıyla karşılaştırır.

- **Politika Sınırı:** Salt okunur karşılaştırmadır; güncel durumu çağırıcı beyanından değil doğrudan GDP kayıtlarından türetir.
- **Girdiler:** Zorunlu: baseline, proof_contract. İsteğe bağlı: repo_id.
- **Çıktılar:** Taban durumdan bu yana değişen kontroller, yeni kapanan kriterler ve regresyon fark dökümü.
- **İş Akışı Rolü:** Çok turlu hata ayıklama döngülerinde doğrulama ilerlemesini ve regresyonları ölçer.
- **Kullanım rehberi:** İşlemleri, yama kanıtlarını ve yapılandırılmış iddiaları doğrulayın (`help-operation-proof-contracts`)

## semantic_idempotency_check

Önceki bir MCP çağrısı ile önerilen yeni çağrıyı sabit katalog özeti altında karşılaştırarak tekrar güvenliğini ölçer.

- **Politika Sınırı:** Salt okunur statik eşdeğerlik analizidir; çağrıları çalıştırmaz veya yeniden deneme yetkisi vermez.
- **Girdiler:** Zorunlu: prior_call, proposed_call, catalog_sha256.
- **Çıktılar:** İdempotentlik sınıflandırması, parametre farkları ve çift yan etki risk notları.
- **İş Akışı Rolü:** Ağ kopması veya zaman aşımı sonrası kurtarma yaparken çift gönderim riskini engeller.
- **Kullanım rehberi:** Kesilen veya belirsiz GDP işlemlerini körlemesine tekrarlamadan kurtarın (`help-recover-uncertain-operations`)

## inspect_uncertainty

GDP işlem ve kanıt kayıtlarından sınırlı bir belirsizlik sicili çıkararak bilinmeyen sonuçları görünür tutar.

- **Politika Sınırı:** Salt okunur tanılamadır; belirsizlik kaydı bulunmaması tek başına tamamlama kanıtı yerine geçmez.
- **Girdiler:** Zorunlu: operation_id. İsteğe bağlı: proof_contract, repo_id.
- **Çıktılar:** Çözülmemiş durum soruları, bayat kontroller ve teyit edilmemiş etkiler sicili.
- **İş Akışı Rolü:** Eşzamansız işlemler belirsiz durumdayken erken "tamamlandı" beyanını önler.
- **Kullanım rehberi:** İşlemleri, yama kanıtlarını ve yapılandırılmış iddiaları doğrulayın (`help-operation-proof-contracts`)

## build_recovery_plan

Kesin GDP işlem kanıtlarına ve isteğe bağlı çağrı karşılaştırmasına dayanarak yetkisiz, güvenli bir kurtarma planı üretir.

- **Politika Sınırı:** Danışman nitelikte salt okunur planlayıcıdır; geri alma, tekrar veya iptali kendisi çalıştırmaz.
- **Girdiler:** Zorunlu: operation_id. İsteğe bağlı: proof_contract, prior_call, proposed_call, catalog_sha256, repo_id.
- **Çıktılar:** Sıralı güvenli kurtarma adımları, gereken ön kontroller ve durma koşulları.
- **İş Akışı Rolü:** Takılan, yarım kalan veya hata veren yama döngülerinden temiz çıkış yolunu planlar.
- **Kullanım rehberi:** Kesilen veya belirsiz GDP işlemlerini körlemesine tekrarlamadan kurtarın (`help-recover-uncertain-operations`)

## rehearse_failure

Mevcut bir işlem için GDP güvenlik kapılarının ve kurtarma kurallarının standart hata senaryolarında nasıl davranacağını simüle eder.

- **Politika Sınırı:** Kayıtlı günlük kanıtları üzerinde salt okunur simülasyondur; canlı hata üretmez veya depoyu değiştirmez.
- **Girdiler:** Zorunlu: operation_id. İsteğe bağlı: proof_contract, prior_call, proposed_call, catalog_sha256, repo_id.
- **Çıktılar:** Hata senaryosu bazında öngörülen güvenlik kapısı tepkileri, kurtarma sınıfları ve ön koşul sonuçları.
- **İş Akışı Rolü:** Kritik yayınlar veya riskli refaktörler öncesinde kurtarma varsayımlarını sınar.
- **Kullanım rehberi:** Kesilen veya belirsiz GDP işlemlerini körlemesine tekrarlamadan kurtarın (`help-recover-uncertain-operations`)
