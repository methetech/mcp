# Gelen yamadan yalnızca seçili dosyaları uygulayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/selected-patch-pathlerini-uygulamak-ve-geri-almak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/apply-selected-patch-paths-and-recover-them/](../../en/help/help-selected-patch-recovery.md)  
> **MCP `doc_id`:** `help-selected-patch-recovery` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Seçili uygulama yamanın bir bölümünü etkiler. Native geri alma işlemi seçili satırlardan daha geniş kapsamlı olabilir.

---

## Uygulanacak yolları seçin

Inspect’te hedef depoyu ve gelen yamayı seçin. Incoming Patch Files bölümünde uygulayacağınız dosyaları seçip diff’lerini inceleyin. Native Windows arayüzünde sağ tıklayıp Apply Selected File(s) komutunu kullanın.

## Gelenler arasında kalan dosyaları inceleyin

Uygulanan yolları Uncommitted Changes, bekleyen yolları Incoming Patch Files bölümünde kontrol edin. Yalnızca güncel diff’i ve kuyruğu doğruladıktan sonra kalan dosyalarla devam edin.

## Dosyaları geri taşımadan önce kapsamı kontrol edin

Native arayüzde Unapply to Incoming bir geri alma işlemine yönlendirir. İşlemin hangi yamayı veya anlık görüntüyü etkileyeceğini inceleyin; etkilenen dosyalar seçili yerel satırlardan daha geniş kapsamlı olabilir. Sonraki düzenlemeleri koruyun ve kapsam belirsizse geri alma kılavuzuna bakın.

Diğer Desktop sürümleri seçili bir parça için ters yama işlemi sunabilir. Bu iki davranışı aynı kabul etmeyin; kapsamı doğrulamadan daha geniş bir geri alma işlemiyle yalnızca tek dosyayı geri çevirmeye çalışmayın.

## Gerçekte uyguladığınız bölümü doğrulayın

Uygulanan dosyaları kapsayan bir kontrol çalıştırıp sonucunu ayrı okuyun. Tam yamaya bağlı kontrol, kısmi uygulama sonrasında bekleyebilir.

prove_patch kullanılabiliyorsa tam gelen yama kimliği ve içerik hash’iyle eşleşen kalıcı tam uygulama kaydını ve yamaya bağlı doğrulamayı arar. Seçili dosyalardaki başarılı kontrol, yamanın tamamının uygulandığını kanıtlamaz.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
