# Apply All hata verirse ne yapmalı?

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/apply-all-yarida-kalirsa-kurtarmak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/recover-when-apply-all-stops/](../../en/help/help-apply-all-recovery.md)  
> **MCP `doc_id`:** `help-apply-all-recovery` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Apply All atomik bir işlem değildir. Tekrar denemeden önce her kaydın sonucunu ve güncel diff’i inceleyin.

---

## Uygulamadan önce kuyruğu inceleyin

Inspect’te hedef depoyu seçip gelen yama kayıtlarını inceleyin. Yalnızca tek bir kayıt veya belirli yollar gerekiyorsa Apply All yerine o seçimi uygulayın.

## Apply All akışını anlayın

Native Windows çalışma alanında GDP uygun bekleyen ve kısmen uygulanmış yamaları birer birer dener. Her yama kendi uygulama kontrolünden ve anlık görüntü adımından geçer. Tek yamanın hatası kaydedilir ve sonraki yamalar yine denenebilir. Apply All tek bir atomik işlem değildir: toplu sonuç hata bildirse bile başarılı değişiklikler çalışma ağacında kalabilir.

Diğer Desktop sürümleri ilk başarısız kayıtta durabilir. Tüm grubun başarısız olduğunu veya kalan bütün kayıtların denendiğini varsaymayın. Kullandığınız sürümün gerçek sonucunu okuyun.

## Çalışma ağacında neyin değiştiğini doğrulayın

Hata sonrasında Inspect’i yenileyin. Uncommitted Changes bölümünü ve güncel diff’i etkilenen yama yollarıyla karşılaştırın. Incoming Patch Files bölümünde bekleyen işleri belirleyin. Sunuluyorsa her yama kimliğini ve hata sonucunu ayrı okuyun.

## Başarılı kayıtları yinelemeden devam edin

Başarısız yamaları diğer kayıtların yaptığı değişiklikler dahil güncel dosyalara göre düzeltin. Yeni istek göndermeden önce belirsiz uygulama ve kuyruk durumlarını netleştirin. Düzeltilmiş kaydı tek başına uygulayıp sonucu doğrulayın. Geri almayı yalnızca gerçek dosya kapsamını inceledikten ve sonraki düzenlemeleri koruduktan sonra kullanın. İlgili kontrolleri ayrı doğrulayın.

> **Yüzey:** `desktop` · **Kategori:** `troubleshooting` · **Kaynak Doğrulama:** 2026-12-07
