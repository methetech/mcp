# İşlemi veya yamayı GDP kayıtlarıyla doğrulayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-proof-ile-operation-ve-patch-dogrulamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/verify-operations-and-patches-with-gdp-proof/](../../en/help/help-operation-patch-proof.md)  
> **MCP `doc_id`:** `help-operation-patch-proof` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Doğru depo ve işlemle başlayın. Yama sonucu, komut sonucu ve MCP doğrulaması farklı soruları yanıtlar.

---

## Tam olarak hangi işlemi doğrulayacağınızı seçin

1. Inspect’te işi alan depoyu açın. Yama veya kontrolü belirleyip güncel sonucunu okuyun.
2. MCP bağlantınız inspect_operation aracını sunuyorsa incoming:<id>, suggestion:<id>, run:<id>, task:<id> veya publication:<id> gibi o işleme ait, türü belirtilmiş operation_id değerini kullanın. Araç seçili depo için kaydedilen sonucu okur.

Hesap Modu yetenek çağrısı zaman aşımına uğrayıp op_cap_ işlem kimliği döndürürse bu tam kimliği, dönen düğüm kimliğini ve @node değerindeki repo_id alanını kullanarak inceleyin. Bu kayıt sorgusudur, yeniden deneme değildir. Sonuç hâlâ bilinmiyorsa veya bulunamadıysa başka değişiklik göndermeden önce asıl işlemi ve gerçek durumu netleştirin.

## Ölçütleri tanımlayın ve doğrulamayı okuyun

1. İki araç da sunuluyorsa build_proof_obligations aracına operation_id ve kontrol etmek istediğiniz ölçütleri verin. Dönen sözleşme hangi koşullara bakılacağını tarif eder.
2. Dondurulmuş sözleşmeyi değiştirmeden verify_operation aracına verin. GDP kendi sınırlı işlem günlüklerindeki kanıtları değerlendirir. Eksik kayıt yerine kendi başarı iddianızı koymayın. Bildirilen kayıtları ve GDP’nin doğrulayamadığı koşulları okuyun. İki doğrulama aracı da işlemi yürütmez veya eksik kanıtı oluşturmaz.

> İstemciniz bu araçları sunmuyorsa sonucu Desktop’tan inceleyebilirsiniz.

## Yamanın tam sürümünü doğrulayın

prove_patch kullanılabiliyorsa kontrol ettiğiniz yama sürümünün incoming_id değerini ve küçük harfli SHA-256 content_hash değerini kullanın. Araç, eşleşen tam uygulama ve yamaya bağlı doğrulama kayıtlarını arar.

> Yalnızca seçili dosyaları uyguladıysanız diff’i yerelde okuyun. Kısmi uygulama, yamanın tamamının yazıldığını göstermez.

## Tekrar denemeden önce kayıtları okuyun

1. Güncel çalışma ağacı diff’ini ve kontrol çıktısını beklediğiniz sonuçla karşılaştırın.
2. Kayıt eksikse tekrar denemeden önce hangi uygulama veya kontrol sonucunun eksik olduğunu bulun. Bir komutun başarıyla çalışması, yamanın tamamının uygulandığını göstermez.

> **Yüzey:** `cross-surface` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-07
