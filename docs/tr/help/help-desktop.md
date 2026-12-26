# GDP Desktop’ta ilk değişikliğinizi inceleyin ve doğrulayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktopi-anlamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/understand-gdp-desktop/](../../en/help/help-desktop.md)  
> **MCP `doc_id`:** `help-desktop` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Deneme amaçlı bir Git deposunda tek satırlık yamayı uygulayıp sonucu doğrulayın. Yerel çalışma Me the Tech hesabı gerektirmez.

---

## Deneme çalışma alanınızı hazırlayın

GDP Desktop’ı başlatıp **Inspect** sayfasını açın (macOS ve Linux’ta GDP Node’u başlatıp klasörü Menü Çubuğu, Sistem Tepsisi veya `gdp repo approve` ile onaylayın ve [GDP Web](https://gdp.methe.tech) üzerinden açın). Çalışma ağacı temiz bir deneme Git deposu—hatta Git başlatılmadan önce yeni bir klasör—kullanabilirsiniz. İlk commit’te deponun kökündeki `README.md` dosyasına `GDP Desktop practice` satırını yazın ve dosyayı satır sonuyla kaydedin.

Windows’ta depo sekme çubuğundaki **+** düğmesini seçip **Add Workspace Folder** seçeneğini açın. Depo kökünü seçin, yalnızca o klasöre izin verin ve devam etmeden önce yeni sekmenin etkin olduğunu doğrulayın. **Home** ekranında yalnızca yerelde çalışacaksanız **Continue without Account** seçeneğini kullanın; yerel yama inceleme ve doğrulama için Me the Tech hesabı gerekmez.

## Yamayı Inspect’te inceleyin ve uygulayın

Bu yama yalnızca `README.md` dosyasını değiştirir. Aşağıdaki diff’i dosya başlıklarıyla birlikte kopyalayın.

~~~diff
diff --git a/README.md b/README.md
--- a/README.md
+++ b/README.md
@@ -1 +1 @@
-GDP Desktop practice
+GDP Desktop practice complete
~~~

Fark metnini (diff) seçili depo sekmesindeki **Yama Girişi (Patch Input)** alanına yapıştırın. **Yama Girişi** üzerine sağ tıklayıp **Patch Doctor Ön Denetimini Çalıştır (Run Patch Doctor / Preflight Check)** seçeneğini kullanın ve tanı sonucunu okuyun. Patch Doctor diske yazmadan farkı doğrular. Farkı ve hedefi inceledikten sonra **Gelen Yama Dosyaları (Incoming Patch Files)** başlığındaki **Uygula (Apply)** işlemini kullanın. Onay penceresinin görünüp görünmeyeceğini etkin otomasyon profiliniz ve gelen yama ayarlarınız belirler.

## Dosyayı ve kontrol sonucunu doğrulayın

**Uncommitted Changes** altında `README.md` dosyasını seçip **Diff Preview** alanını okuyun (temiz depo dosyalarını doğrudan görmek için **All Files** görünümüne de geçebilirsiniz). Eski satırın yerine `GDP Desktop practice complete` yazıldığını görmelisiniz. Inspect terminaline `git diff --check` yazıp **Run** seçeneğini kullanın. Bu çalıştırmanın sonucunu okuyun; başarılı bir boşluk kontrolü hiç çıktı üretmeden temiz biçimde bitebilir.

Diff ve kontrol sonucu iki ayrı bilgidir. Diff beklediğiniz düzenlemenin bulunduğunu, kontrol ise Git’in incelediği değişikliklerde boşluk hatası bulup bulmadığını gösterir. Apply veya kontrol hata verirse tekrar denemeden önce tam sonucu okuyun.

## GDP güncellemelerini kontrol edin

Native Windows GDP Desktop’ta **Home** sayfasını açıp **Updates** kartını kontrol edin (kurulu sürümünüz sol alt kenar çubuğu altbilgisinde de görünür). **Check for Updates** ile kurulu paketinizi yayımlanan en güncel sürümle karşılaştırın ve sunuluyorsa Microsoft Store’u açın. macOS ve Linux’ta Menü Çubuğu ya da Sistem Tepsisinden **Check for Updates** çalıştırın veya terminalde `gdp update check` komutunu kullanın. Güncellemeden sonra GDP’yi yeniden açıp kurulu sürümü doğrulayın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
