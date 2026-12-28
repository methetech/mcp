# Kesilen veya belirsiz GDP işlemlerini körlemesine tekrarlamadan kurtarın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/belirsiz-gdp-islemlerini-kurtarma/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/recover-uncertain-gdp-operations/](../../en/help/help-recover-uncertain-operations.md)  
> **MCP `doc_id`:** `help-recover-uncertain-operations` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Yeni etki öncesinde özgün işlemi uzlaştırın, anlamsal niyeti karşılaştırın; salt okunur kurtarma ve hata provası araçlarını kullanın.

---

## Önce özgün sonucu uzlaştırın

Zaman aşımı, bağlantı kesilmesi, iptal veya kısmi sonuçta özgün türlendirilmiş işlem kimliğini saklayın; kaydını, güncel depoyu ve kanıt durumunu inceleyin. `build_recovery_plan` kesin GDP kanıtı ve isteğe bağlı sabitlenmiş anlamsal karşılaştırmadan sınırlı tavsiye türetir. Plan kendi başına yetki vermez veya onarım/yeniden çalıştırma yapmaz.

## Benzer anlatım yerine kesin niyeti karşılaştırın

`semantic_idempotency_check` ile iki kesin MCP çağrı nesnesini çağıranın etkin katalog SHA-256 değeri karşısında karşılaştırın. GDP doğrulama ve önizleme kanıtı isteklerin karşılaştırılmasını sağlayabilir; eşleşen niyet veya tekilleştirme anahtarı bağımsız tekrar yetkisi vermez, önceki hatayı kanıtlamaz veya aynı hedef durumunu garanti etmez. Gerektiğinde güncel dalı, yolları, politikayı, parmak izlerini ve harici kayıtları doğrulayın.

## Hata provası yapın ve güvenli sonraki adımı seçin

`rehearse_failure`, mevcut işlem için kayıtlı günlüğü, isteğe bağlı schema-v2 sözleşmesini ve önceki/önerilen çağrı karşılaştırmasını kullanarak standart kurtarma sınıflarını simüle eder. Gerçek hata tetiklemez, tekrar çalıştırmaz, dosya değiştirmez. Tavsiyeyi ve karşılanmamış önkoşulları okuyun. Özgün etki gerçekleştiyse yalnızca kalan kısmı doğrulayın veya onarın; gerçekleşmediyse ve yeniden deneme güvenli ve açıkça yetkiliyse kesin istekle ilerleyin. Kanıt yetersizse durup belirsizliği bildirin. Tavsiyeyi otomatik yıkıcı işleme dönüştürmeyin.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
