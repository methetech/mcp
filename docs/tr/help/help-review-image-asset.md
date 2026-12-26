# MCP üzerinden görsel gönderin ve dönüştürün

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gorsel-asset-degisikligini-incelemek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/review-an-image-asset-change/](../../en/help/help-review-image-asset.md)  
> **MCP `doc_id`:** `help-review-image-asset` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Desteklenen bir rotada görsel araçları, hedef depo dosyasını değiştirmeden bekleyen inceleme kaydı oluşturur.

---

## Görsel incelemesini kuyruğa alın

GDP MCP kataloğu, PNG/JPEG depo kaynağı veya gönderilen görsel verisiyle hedef yol ve bilinçli create/replace işlemini alan submit_image_asset aracını sunar. transform_image_asset crop, resize, rotate, flip, thumbnail, EXIF yön normalleştirme, arka planı düzleştirme, alpha ayarı, biçim dönüştürme ve sıkıştırma gibi deterministik, üretken olmayan dönüşümler uygular. Araç açıklamasının görünmesi seçili rotada çalıştırılabileceğini kanıtlamaz: güncel Account Mode yetki kontrolü her iki araç için compiler_implemented=false ve execution_admissible=false bildirir.

## Doğrulanmış önizlemeyi inceleyin

Yetkili bir yürütme rotası bu araçları destekliyorsa sonuç bir önizleme ve bekleyen inceleme kaydı sunar. Dönen kaynak, depo, hedef yol, create/replace işlemi, boyutlar, dosya boyutu ve SHA-256 değerini inceleyin. Her kurulu Desktop sürümünde belirli bir menü veya panel bulunduğunu varsaymayın.

Kaynak güvenli bir PNG/JPEG depo yolu veya gönderilen görsel verisi olabilir. Göndermeden önce hedefi ve üzerine yazma niyetinizi doğrulayın.

## Yerelde uygulayın veya reddedin

Kuyruğa alınmış görseli uygulamak veya reddetmek MCP çağrısından ayrı ve desteklenen yerel bir inceleme yüzeyi gerektirir. İncelenen native Store Shell kaynağında Image Asset Review paneli görünmüyor; kurulu sürümünüzde inceleme işlemi yoksa kaydı beklemede bırakın. Yerel uygulamadan sonra hedefi ve diff’i kontrol edin.

Yetki kontrolü execution_admissible=false bildirdiği sürece bu araçları seçili Account Mode rotasında yeniden denemeyin. Desteklenen bir rota veya yerel inceleme yüzeyi sunulursa uygulama ya da ret işleminden önce onu ayrıca doğrulayın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
