# Inspect’te uygulanmış bir GDP yamasını geri alın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-geri-alma-gecmisini-kullanmak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/use-gdp-rollback-history/](../../en/help/help-rollback-history.md)  
> **MCP `doc_id`:** `help-rollback-history` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-06

Inspect’te geri alma, GDP yamasının kapsadığı dosyaları uygulama öncesindeki hâline döndürebilir. Önce o dosyalarda sonradan yaptığınız düzenlemeleri kontrol edin.

---

## Hangi dosyaların geri alınabileceğini kontrol edin

GDP, yamanın kapsadığı dosyaların uygulamadan önceki durumunu kaydeder. Geri alma bu dosyaların güncel içeriğinin üzerine yazabilir. Yamanın oluşturduğu dosyalar kaldırılabilir. Güncel yerel geri alma uygulamasında, uygulama sonrası SHA-256 kaydı varsa normal geri alma önce bu değeri güncel dosyayla karşılaştırır. Güvensiz hedefler ve eşzamanlı değişiklikler reddedilmeye neden olabilir.

concurrent_modification bildirilirse etkilenen dosya yollarını okuyun ve sonraki düzenlemeleri koruyun. Yalnızca hatayı ortadan kaldırmak için geri almayı zorlamayın. Güncel değişikliklerin sadece bir kısmı tersine çevrilecekse açıkça incelenmiş düzeltici bir diff kullanın.

> Bu kayıt, yamanın kapsadığı dosyalar içindir. Korumanız gereken sonraki düzenlemelerin ayrı bir kopyasını alın.

## Geri almadan önce yamayı ve hedefi kontrol edin

1. Inspect’te hedef depoyu seçin. Güncel değişiklikleri inceleyin ve geri almak istediğiniz uygulanmış yamayı doğrulayın.
2. Seçili yamanın uygulanmış dosyaları varsa geri alma işlemi bu dosyaları tersine çevirebilir. Yoksa son kullanılabilir anlık görüntüyü kullanabilir. Hangi işlemi etkileyeceği belirsizse önce güncel diff’e bakın.
3. Hedef ve kapsam doğruysa araç ipucunda uygulama öncesi geri alma anlık görüntüsünü geri yükle (`Restore pre-apply rollback snapshot`) yazan düğmeyi kullanın. Durum çubuğundan sonucu okuyun.

## Geri alınan dosyaları doğrulayın

1. Etkilenen dosyalar için Uncommitted Changes bölümünü ve diff’i inceleyin. Korumak istediğiniz sonraki düzenlemelerin yerinde olduğunu kontrol edin.
2. Incoming Patch Files bölümüne bakın. Geri alınan yama yeniden incelemeye açılabilir. Tekrar uygulamadan önce incelemek mi, reddetmek mi istediğinize karar verin. Yerel anlık görüntüyü geri yüklemek uzak Git commit’ini tersine çevirmez veya dağıtımı geri almaz; değişiklik yayımlandıysa bu hedefleri ayrı doğrulayın.

> GDP’nin geri alma işlemini uygulanmış GDP yaması için kullanın. Discard, yerel Git değişikliklerini etkiler ve kapsamı daha geniş olabilir.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
