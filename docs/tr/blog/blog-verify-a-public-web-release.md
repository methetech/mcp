# Bir web yayını nasıl doğrulanır?

> **Canlı Kanonik Sayfa:** https://methe.tech/blogum/web-yayinini-dogrulama/  
> **İngilizce Sürüm:** [https://methe.tech/blog/verify-a-public-web-release/](../../en/blog/blog-verify-a-public-web-release.md)  
> **MCP `doc_id`:** `blog-verify-a-public-web-release` · **Koleksiyon:** `blog` · **Güncelleme:** 2026-12-28

Web yayını sonrasında ziyaretçilerin ne gördüğünü kaynak revizyonu, dağıtım kimliği ve canlı URL üzerinden doğrulayın.

---

## Yerel kanıt ve canlı yayın

Yerel Git revizyonu, başarılı test veya GDP checkpoint'i tek başına canlı yayını kanıtlamaz. Yayımlama yetkisi ayrı bir adımdır. Dağıtım kimliği ile herkese açık URL'nin bağımsız geri okumasını eşleştirin; canlı sonuç yoksa yalnızca yerel doğrulamayı raporlayın.

## Kaynağı, dağıtımı ve canlı sonucu kayda alın

Onaylanan değişikliği içeren Git revizyonunu ve bu kaynaktan üretilen dağıtımın kimliğini kaydedin. Ardından ziyaretçinin kullandığı herkese açık adresi açın. HTTP durumunu, kanonik adresi ve yanıtta tanıyabileceğiniz görünür bir değişikliği not edin. Yeni bir makale yayımlıyorsanız makalenin tam başlığı ve giriş paragrafından bir bölüm bu iş için uygundur.

Etkilenen her alan adını kendi canlı adresinden kontrol edin. Dağıtım etkinleşmiş olsa bile yayılım sırasında özel alan adı bir süre önceki belgeyi sunabilir. Gözlemler aynı sürümü gösterene kadar yayının doğrulama durumunu beklemede tutun.

## Bağlantıları ve dosyaları ziyaretçinin kullandığı şekilde kontrol edin

İki dilli bir makale için her iki adresi açın. Her sayfa kendi adresini kanonik olarak göstermeli ve diğer dildeki eşine doğru dil koduyla bağlantı vermeli. İki adres de beklenen belgeyi sunduğunda sitemap’i kontrol edin. Aynı içerik ailesinde bulunmayan bir adresin 404 döndüğünü doğrulayın. Tarihsel bir bağlantıyı izleyip yönlendirmenin tam hedefini ve korunması gereken sorgu parametrelerini kontrol edin.

Yayından önce bir sekme açın ve yeni sayfayı temiz bir sekmede kontrol ederken ilk sekmeyi açık tutun. Eski sekmede, ihtiyaç duyulduğunda stil dosyası veya modül yükleyen bir arayüzü açın. Önceki sürümün hash’li dosyası doğru içerik türüyle dönmeli. Ardından yeni sayfayı sitenin service worker’ının kurulu olduğu bir tarayıcı profilinde açın. Bu iki kontrol, ziyaretçinin yayın sırasında karşılaşabileceği farklı durumları kapsar.

## Geri dönüşte de aynı kanıtı kullanın

Onaylı kaynak revizyonunu, etkin dağıtım kimliğini, canlı adresleri ve beklenen sonuçları tek kayıtta tutun. Bir kontrol başarısızsa değişiklik yapmadan önce kanıtı saklayın. Hangi belgenin değiştiğini, hangi dosyanın yüklenmediğini ve sorunun hangi alan adında görüldüğünü kaydedin. Sunumu önceki sürüme döndürdüğünüzde aynı kontrolleri geri yüklenen sayfa ve her iki dosya nesli üzerinde çalıştırın.

Bir dağıtımı bilerek atladıysanız sonraki yayının hangi değişiklikleri içereceğini kontrol edin. Sonraki push, kaynak ağacının tamamını derler ve daha önce beklemeye aldığınız bir değişikliği de yayına taşıyabilir. Bitmemiş işi production dalının dışında tutun veya değişiklik hazır olana kadar etkin kalan bir build kontrolü kullanın.

Rezervasyon, ödeme ve kimlik doğrulama çevresindeki canlı kontrollerde herkese açık davranışı salt okunur isteklerle doğrulayın. Veri yazan akışları izole bir ortamda, sentetik oturumlar ve kontrollü sağlayıcılarla deneyin.
