# Inspect sonuçlarından devir notu hazırlayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/proofloop-evidence-incelemek-ve-context-export-almak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/review-and-export-proofloop-evidence/](../../en/help/help-proofloop-context-export.md)  
> **MCP `doc_id`:** `help-proofloop-context-export` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Devir, doğrulanmış görev durumunu taşır; yürütme yetkisini taşımaz. ProofLoop ve Context Export kontrolleri Desktop sürümüne göre değişir.

---

## Son yerel sonucu okuyun

Inspect’te hedef depoyu seçin. Uygulanan değişiklikleri, hâlâ bekleyen önerileri ve gerçek kontrol sonuçlarını belirleyin. Depo ve dal ile sunulan tam işlem kimliklerini kaydedin.

## Küçük bir devir hazırlayın

Hedefi, kısıtları, ilgili değişen yolları, doğrulanmış sonuçları, açık sorunları ve sonraki adımı kaydedin. Yalnızca sonraki okuyucunun ihtiyaç duyduğu diff’i veya çıktıyı kopyalayın.

checkpoint_context sunan hesaba bağlı bir bağlantıda mevcut Lane’in durumunu kaydedip checkpoint’i doğrulayın. Sohbet değiştirmeden önce devamlılık kılavuzuna bakın.

## Paylaşmadan önce içeriği inceleyin

Kimlik bilgilerini, özel yolları, gereksiz kaynak içeriğini ve ilgisiz çıktıları kaldırın. Doğrulanmış işlemlerle bekleyen veya belirsiz sonuçları ayırın. Bazı geliştirme Desktop sürümleri ProofLoop Evidence, Context Export veya Provider Preview pencerelerini sunar; native Store arayüzünde bu kontrollerin bulunduğunu varsaymayın.

## Hedefi ve taslağı inceleyin

Hedef sohbeti veya sağlayıcıyı açın ve göndermeden önce taslağı inceleyin. Devir yeni yetki, araç yürütmesi veya tamamlanma kanıtı değildir. İşe devam ederken seçili depoyu ve sonuç bekleyen işlem kayıtlarını yeniden doğrulayın.

Desteklenen bir rotada `submit_reviewer_reply`, incelenmiş Context Export `context_packet` ve `reply_text` girdilerini alır; tespit edilen diff’i yalnızca yerel inceleme için kuyruğa alır. Yama uygulamaz, komut yürütmez veya harici sağlayıcıya göndermez. Önce etkin araç sözleşmesini kontrol edin.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
