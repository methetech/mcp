# GDP’de paralel çalışmayı koordine edin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdpde-paralel-calismayi-koordine-etmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/coordinate-parallel-work-in-gdp/](../../en/help/help-parallel-workspace-work.md)  
> **MCP `doc_id`:** `help-parallel-workspace-work` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-06

Paralel çalışma gereksiz beklemeyi azaltabilir; ancak her görev, depo kapsamı, işlem ve sonuç bağımsız biçimde tanımlanabilmelidir.

---

## Bağımsız çalışma kapsamları belirleyin

Bir depoda birden fazla asistan veya ajan çalışıyorsa her birine açık hedefi, değiştirebileceği dosya yolları veya sembolleri ve kabul ölçütleri olan ayrı bir iş verin. GDP Task ve ilgili Lane, o işin devamlılığını sağlar. Ayrı çalışma kapsamları ayrı Git çalışma ağaçları oluşturmaz ve ek izin vermez.

Değişiklik istemeden önce güncel dalı, değişmiş dosyaları ve ilgili koordinasyon kayıtlarını inceleyin. Değişiklikler bilinçli olarak koordine edilmiyorsa aynı dosyayı veya sembolü iki çalışana birden vermeyin. Mevcut Lane aynı görevi sürdürecekse yeni ve yinelenen bir görev oluşturmak yerine checkpoint’ini geri alın.

## Çalışma alanı koordinasyonunu inceleyin

Bağlantı sunuyorsa `inspect_workspace_coordination` ilgili konuşmaları, dikkat gerektiren kayıtları ve etkin dosya veya sembol sahipliklerini okur. Çalışılan depoya ve dosya yollarına veya sembollere göre filtreleyin. Kapsamlar çakışıyorsa değişiklik yapmadan önce sahipliği netleştirin.

Varsa `manage_workspace_coordination` yetkili iş ortaklarının konuşma oluşturmasına veya sürdürmesine, bulgu ve devir notu paylaşmasına ya da güncellemeleri onaylamasına olanak tanır. Yalnızca gerçek ekip mesajlarına yanıt verin; sistemin yaşam döngüsü olayını açıklamak gerekiyorsa yeni gönderi kullanın. Konuşma işlemleri kaynak kodu düzenlemez, sahiplik yetkisi vermez ve depo değişikliklerini yetkilendirmez.

Konuşma, sahiplik kaydı veya görevlendirme doğrulama kanıtı değildir. Kararları ve engelleri açıkça belirtin; başka Lane bir güncelleme paylaştı diye görevinin tamamlandığını varsaymayın.

## Bağımsız kontrolleri çalıştırın

İlgili kontroller için tek bir `submit_suggested_checks` grubu gönderin. Bir kontrol diğerine bağlıysa sıralı ve ilk hatada duran yürütme tercihini kullanın. Gerçekten bağımsız komutlar için desteklenen parallel-lanes yürütme tercihi, yerel çalışma zamanı ve politika izin verdiğinde ayrı kontrol yuvaları isteyebilir.

Paralel zamanlama işlemin kabul edileceğini veya tamamlanacağını garanti etmez. Her kontrolün kimliğini, yürütme durumunu ve çıkış sonucunu okuyun. `await_gdp_cycle` ile ilgisiz depo hareketleri yerine bilinen tam işlemi veya kontrol grubunu izleyin. Kısmi başarı tüm komutların başarılı olduğu anlamına gelmez.

## Sonucu netleştirin ve devredin

Bir işlem bekliyorsa veya sonucu belirsizse ilgili işlem kaydı ya da gerçekleşmesi beklenen sonuç doğrulanana kadar tam değişiklik kapsamına dokunmayın. Yalnızca çakışma yaratmayan bağımsız çalışmayı sürdürün. Bekleme süresini doldurmak için aynı değişiklik isteklerini yeniden göndermeyin.

Git yayını istemeden önce birleştirilmiş değişiklikleri inceleyin ve uygun entegrasyon kontrollerini çalıştırın. Yalnızca amaçlanan commit yollarını seçin; başka göreve ait commit edilmemiş değişiklikleri koruyun. Devam eden her Lane için önemli kararları, doğrulanmış sonuçları ve sonraki adımı checkpoint’e kaydedin. Gerçek canlı yayını veya istenen diğer sonucu Git yayınından ayrı doğrulayın.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
