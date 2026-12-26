# GDP Cloud kullanımını ve bekleyen işleri anlayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-cloud-kullanim-ve-kuyrugunu-anlamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/understand-gdp-cloud-usage-and-queue/](../../en/help/help-usage-and-queue.md)  
> **MCP `doc_id`:** `help-usage-and-queue` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Cloud kullanımı, barındırılan işin durumu ve Inspect’teki yerel kuyruk akışın farklı bölümleridir. Yeniden denemeden önce bekleme nedenini okuyun.

---

## Hesabınıza ait kullanımı okuyun

Oturum açtığınız Me the Tech hesabındaki güncel plan ve kullanım bilgilerine bakın. Rakamları karşılaştırmadan önce hesap dönemini ve kalan Gateway Token bütçesini kontrol edin.

Güncel kaynak ölçüm modelinde Gateway Token hem veriyi hem de altyapı çalışmasını dikkate alır. Rezervasyon, kesinleşen kullanım ve kalan kapasite için [GDP Gateway Token kullanımını anlayın](https://methe.tech/yardim/gdp/gdp-gateway-token-kullanimini-anlamak/) rehberine bakın.

## İşin durumunu ve bekleme nedenini okuyun

İstemci veya hesap ekranı Cloud işini gösteriyorsa durumuna ve bekleme nedenine bakın. Aynı depodaki önceki iş henüz tamamlanmamışsa, paylaşılan kapasite doluysa, veritabanı baskısı yüksekse veya hesap etkin iş, burst ya da bekleyen iş sınırına ulaşmışsa yeni iş bekleyebilir. Kota veya güvenlik nedeniyle verilen kesin ret, kuyrukta bekleme değildir. Sonuç belirsizse yeni istek göndermeden önce aynı işi inceleyin.

## Yerel sonucu Inspect’te doğrulayın

Desktop’ta hedef depoyu açın. Öneriyi Incoming Patch Files bölümünden, uygulanan değişiklikleri diff’ten ve kontrolleri terminalden doğrulayın. Kullanım sayacı veya Cloud işinin durumu, yerelde dosya değiştiğini ya da kontrolün geçtiğini tek başına göstermez.

> **Yüzey:** `cloud` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-07
