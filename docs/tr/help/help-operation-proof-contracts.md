# İşlemleri, yama kanıtlarını ve yapılandırılmış iddiaları doğrulayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-islem-ve-yama-iddialarini-dogrulama/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/verify-gdp-operation-and-patch-claims/](../../en/help/help-operation-proof-contracts.md)  
> **MCP `doc_id`:** `help-operation-proof-contracts` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Açık kriterleri sabitleyin, GDP’nin kendi işlem günlüğü kanıtlarını kullanın; doğrulanmış sonucu eksik veya çelişkili kanıttan ayırın.

---

## Kanıt yükümlülüklerini tek kimliğe sabitleyin

Kesin türlendirilmiş işlem kimliği seçin (incoming:, suggestion:, run:, task: veya publication:). `build_proof_obligations`, bir ila 24 açık anahtarlı başarı kriterini schema-v2 kanıt sözleşmesine sabitler. Sabit sözleşme kanıt planıdır, tamamlanmış doğrulama değildir. Dönen sözleşmeyi değiştirmeden saklayın; kanıt kimliği veya doğrulama bayrağı uydurmayın.

## İşlemi, yamayı veya iddiayı doğrulayın

`verify_operation`, sabit sözleşmeyi GDP’ye ait sınırlı işlem günlüğü kanıtıyla değerlendirir. `prove_patch`, kesin incoming yamayı kalıcı tam uygulama kayıtları ve hash’e bağlı doğrulama kayıtlarından sınıflandırır; kuyrukta bulunmak veya ilişkisiz başarılı kontrol tam uygulamayı ya da doğrulamayı kanıtlamaz. `verify_claim` desteklenen tek yapılandırılmış işlem veya patch_verified iddiasını yeniden türetir. Ajan anlatımı, güven skoru, kimliği ve çağıranın verdiği kanıt yetkili değildir.

## Sonucu denetleyin ve karşılaştırın

`audit_evidence_gaps` eksik, eski, çelişkili veya doğrulanamayan kanıtı belirler; kanıt yokluğu otomatik hata değildir. `evidence_diff` kaydedilmiş kanonik verify_operation başlangıcıyla güncel yeniden türetilen kanıtı karşılaştırır. `inspect_uncertainty` sınırlı belirsizlik kaydı verir; boş kayıt tamamlanma kanıtı değildir. Bunlar salt okunurdur; yama uygulamaz, yürütmez, tekrarlamaz veya yayınlamaz. Kanıtı sabit kriterlerle sınırlı görün; bu kriterler dışındaki gerçek davranışı ayrıca doğrulayın.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
