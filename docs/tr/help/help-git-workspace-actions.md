# GDP Desktop’ta Git işlemlerini kullanın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktop-git-islemlerini-kullanmak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/use-git-actions-in-gdp-desktop/](../../en/help/help-git-workspace-actions.md)  
> **MCP `doc_id`:** `help-git-workspace-actions` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

Native Inspect’te Commit ve Push depo genelindeki değişiklikleri dahil edebilir. Bir dosya satırını seçmek işlemin kapsamını daraltmaz.

---

## Commit’e nelerin dahil olacağını kontrol edin

Native Windows çalışma alanında hedef depoyu seçin; staged, unstaged ve yeni dosyaları inceleyin. Commit düğmesi commit oluşturmadan önce depo genelindeki değişiklikleri stage eder. Uncommitted Changes altında tek satır seçmek işlemi o satırla sınırlamaz.

Daha dar commit için Git istemcinizi veya desteklenen seçili Git yayını akışını kullanın. Amaçlanan bütün yolları inceleyin ve diğer çalışanların değişikliklerini koruyun.

## Commit veya Push seçin

Commit değişiklikleri yerelde kaydeder. Push depo değişikliklerini stage edip commit etmeyi dener, ardından normal Git push çalıştırır. Yalnızca push işlemi değildir. İstemeden önce dalı, upstream’i ve staged kapsamını doğrulayın.

Commit ve push sonuçlarını ayrı okuyun: yeni commit oluşmadan push başarılı olabilir, başarısız push ise yerel commit bırakabilir. Git push CI veya canlı yayın başarısını kanıtlamaz.

## Pull öncesinde dalı kontrol edin

Native çalışma alanı fast-forward-only pull ister. Önce yerel değişiklikleri, güncel dalı ve upstream’i inceleyin. Git reddederse hata sonucunu okuyun; yinelemeden önce çalışma ağacını veya dalı uzlaştırın.

## Discard’ı yalnızca silmek istediğiniz değişiklikler için kullanın

Native çalışma alanında Discard Local Changes, izlenen çalışma ağacı dosyalarını Git indeksinden geri yükler ve izlenmeyen dosyaları kaldırır. Tek satır seçmek bu kapsamı daraltmaz. Diğer Desktop sürümleri izlenen dosyaları HEAD’den geri yükleyebilir. Onayı okuyun ve işlemden önce saklamanız gereken işi koruyun.

Uygulanmış GDP yaması için ayrı GDP geri alma akışını kullanın. Her iki işlemden sonra oluşan diff’i inceleyin.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
