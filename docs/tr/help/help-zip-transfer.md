# Inspect’te depo ZIP dosyası alın ve içe aktarın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/repository-zip-dosyalarini-guvenle-export-ve-import-etmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/export-and-import-repository-zip-safely/](../../en/help/help-zip-transfer.md)  
> **MCP `doc_id`:** `help-zip-transfer` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Native ZIP dışa aktarma depo içeriğini filtreler. ZIP içe aktarma dosyaları okudukça yazar; hata kısmi değişiklik bırakabilir.

---

## Hedef depodan dışa aktarın

Inspect’te hedef depoyu seçip Export ZIP kullanın. Native dışa aktarma, izlenen dosyaları ve uygun izlenmeyen dosyaları içerir. Varsayılan olarak yapılandırılmış ignore kurallarını gözetir; hassas yolları, Git iç verilerini ve güvensiz bağlantıları dışarıda bırakır. Boyut sınırları bazı dosyaların atlanmasına neden olabilir.

Sunuluyorsa sonuçtaki dosya sayısını ve atlanan dosya bilgilerini okuyun. Paylaşmadan önce gerçek arşivi açıp inceleyin; dışa aktarma eksiksiz depo yedeği değildir.

## Açmadan önce arşivi inceleyin

İçe aktarmadan önce ZIP’i ve dosya yollarını inceleyin. Hedefteki mevcut dosyaların kurtarma kopyasını saklayın. İçeriği veya üzerine yazma kapsamı belirsizse deneme deposu seçin.

Native içe aktarma; üst klasöre kaçış, mutlak yol, sembolik bağlantı kaydı ve korumalı hedefleri reddeden yol sınırı ve boyut kontrolleri uygular. Varsayılan sınırlar 10.000 kayıt, toplam 512 MiB açılmış veri, dosya başına 50 MiB ve yeterince büyük kayıtlar için 100 sıkıştırma oranıdır. Bu kontrolleri hiçbir dosya yazılmadan önce bütün kayıtların doğrulandığı garantisi olarak görmeyin.

## Doğru sekmede Browse ile içe aktarın

Native Inspect’te hedef depoyu seçip Browse ile ZIP seçin. Bu işlem doğrudan içe aktarmayı başlatabilir. İçe aktarma kayıtları sıralı kontrol edip yazar; mevcut dosyaların üzerine yazılabilir. Bildirilen sonucu okuyup Uncommitted Changes bölümünü inceleyin.

## Hata sonrası yazılmış dosyaları kontrol edin

Sonraki bir doğrulama veya dosya sistemi hatası, önceki kayıtları yazılmış veya geçerli dosyayı kısmen yazılmış bırakabilir. Native ZIP içe aktarma, olağan yamalar için kullanılan uygulama öncesi geri alma anlık görüntüsünü oluşturmaz. Yinelemeden önce mevcut dosyaları inceleyin; ayrı kurtarma kopyanızdan yalnızca gerekli olanları geri yükleyin.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
