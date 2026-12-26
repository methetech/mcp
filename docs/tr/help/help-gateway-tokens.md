# GDP Gateway Token kullanımını anlayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-gateway-token-kullanimini-anlamak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/understand-gdp-gateway-tokens/](../../en/help/help-gateway-tokens.md)  
> **MCP `doc_id`:** `help-gateway-tokens` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

GDP Gateway Token, yapay zekâ modelinin token miktarını veya yerel yürütme iznini değil, yönetilen Gateway kullanımını ifade eder. Bir isteği yinelemeden önce kalan kotayı ve mevcut işin durumunu kontrol edin.

---

## Gateway Token neyi ölçer?

GDP Gateway Token, yönetilen GDP Gateway'in kullanım birimidir. V2 ölçüm modeli, istek ve yanıt baytlarını Worker istekleri ve CPU süresi, D1 satır okuma ve yazma, Durable Object istek ve süre kullanımı ile WebSocket mesajları gibi atfedilebilir altyapı maliyetleriyle birleştirir. Gateway her kaynak metriğinin gözlemlenmiş mi tahmin edilmiş mi olduğunu kaydeder; telemetri bulunmadığında işlem türüne özel tahminler kullanır. Bu nedenle farklı işlemlerin tüketimi farklıdır; her araç çağrısı sabit miktarda Gateway Token tüketmez.

Gateway Token, yapay zekâ modeli sağlayıcınızın ücretlendirdiği giriş veya çıkış token'ı değildir. Model aboneliği veya model API bakiyesi, GDP hesap kotasından ayrıdır. Me the Tech hesabı olmadan yerelde GDP Free kullanımı da yönetilen Gateway kullanımından farklıdır.

## Kullanımı ve rezervasyonları okuyun

Oturum açtığınız Me the Tech profilinde GDP Cloud bölümüne gidin. Güncel planı, kullanımı ve kalan Gateway Token miktarını kontrol edin. Rakamları aynı kullanım dönemi içinde karşılaştırın.

Hizmet, bir işlemi kabul etmeden önce tahmini bir kota miktarını rezerve edebilir. Kesinleştirme, gözlemlenen aktarım baytları ve kullanılabilir kaynak ölçümlerine göre son kullanım miktarını kaydeder; telemetri eksikse işlem türüne özel tahminler kullanır ve kullanılmayan rezervasyon miktarını serbest bırakır. Varsayılan rezervasyon süresi beş dakikadır; süresi dolan rezervasyonlar sonraki kota kontrolünde geri alınır. Kalan kapasite, hem kesinleşen kullanımı hem de devam eden rezervasyonları hesaba katar. Aynı hesabı kullanan birden fazla cihaz ortak hesap kotasından yararlanabilir.

## Kota azaldığında veya yetersiz olduğunda

Yönetilen bir istek kota nedeniyle kabul edilemiyorsa ilgili hesabı, mevcut kotayı ve kullanım dönemini kontrol edin. Güncel plan karşılaştırması için Fiyatlandırma sayfasına, size uygulanan kullanım hakkı için hesabınıza bakın. Bekleyen bir iş veya belirsiz bir sonuç varsa yeni istek göndermeden önce mevcut işlemin ya da işin durumunu inceleyin. Yeni bir istek, öncekinin başarısız olduğunu kanıtlamaz.

İstediğiniz veriyi görev için gerekli depo, dosyalar ve kanıtlarla sınırlayın. Hedefli okumalar gereksiz veri aktarımını azaltabilir; isteği işlemek için gereken kaynak tüketimi de önemlidir.

## Kullanımı yerel işlem kanıtından ayırın

Kalan kota, yerel yürütmeye, depo erişimine veya yayına izin vermez. Rezerve edilmiş ya da kesinleşmiş bir tüketim, yamanın uygulandığını, kontrolün geçtiğini veya commit'in pushlandığını kanıtlamaz. GDP Desktop'ta seçili çalışma alanını ve ilgili işlem kanıtını doğrulayın.

> **Yüzey:** `cloud` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-07
