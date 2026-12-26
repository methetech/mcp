# GDP Desktop’ta yamayı düzenleyin ve uygulayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktopta-yamayi-duzenlemek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/edit-a-patch-in-gdp-desktop/](../../en/help/help-desktop-manual-patch.md)  
> **MCP `doc_id`:** `help-desktop-manual-patch` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Patch Input düzenlenebilir gelen yama panelidir. Yamayı yapıştırın veya açın, hedefi inceleyin ve mevcut içeriği gözden geçirdikten sonra Apply kullanın.

---

## Doğru depoda Patch Input’u açın

Inspect’te hedef depo sekmesini seçin. Desteklenen yamayı Paste veya Browse ile yükleyin. Dosya yollarını ve güncel metni inceleyin. Native Windows çalışma alanında gelen satırları seçmek Patch Input’ta seçili diff parçalarını gösterebilir; tüm gelen içeriği incelemek için satır seçimini kaldırın. Seçimi değiştirmeden önce korumak istediğiniz kaydedilmemiş metni kopyalayın.

## Diff’i inceleyin ve ön kontrolden geçirin

Yamayı uygulamadan önce Yama Girişi (Patch Input) sağ tık menüsünden Patch Doctor Ön Denetimi (Run Patch Doctor / Preflight Check) seçeneğini kullanın. Sonucu okuyun. Patch Doctor depo dosyalarına yazmaz.

Native metin menüsünde duruma bağlı olarak Paste & Replace All, Format & Clean Diff (Strip Fences), Save Edited Patch ve Lock Diff Headers veya Unlock Diff Headers seçenekleri de sunulur. Düzenlenmiş yamayı kaydetmek inceleme kaydını günceller, çalışma ağacına yazmaz. Diff biçimini düzeltmek eski dosya içeriğini onarmaz.

## Gelen yamayı uygulayın veya reddedin

Tam depoyu, yamayı ve seçimi inceleyin. İncelenen yama için Apply, seçili gelen yollar için Apply Selected File(s) kullanın. Reject kuyruk kaydını günceller; önceden uygulanan işi geri almaz. Birden fazla kayıt bekliyorsa Apply All ve Reject All işlemlerini ayrı değerlendirin.

Elle inceleme istiyorsanız onay penceresine güvenmeden önce Auto-Apply ve etkin otomasyon profilini kontrol edin.

## Yeniden denemeden önce yama tabanını kontrol edin

Patch Doctor veya Apply uyumsuzluk bildirirse depo durumunu yenileyin, etkilenen dosyayı okuyup değişiklik bloğunu güncel içerikle karşılaştırın. Yalnızca nedeni giderdikten sonra tekrar deneyin. Oluşan diff’i ve kontrolleri ayrı doğrulayın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
