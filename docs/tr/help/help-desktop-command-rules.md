# GDP Desktop’ta genel izin ve engel komutlarını yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/izin-verilen-ve-engellenen-komutlari-yonetmek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-allowed-and-blocked-commands/](../../en/help/help-desktop-command-rules.md)  
> **MCP `doc_id`:** `help-desktop-command-rules` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

İzin Verilen Komutlar (Allowed Commands) ve Engellenen Komutlar (Blocked Commands) listeleri bir GDP Desktop kurulumundaki tüm depolara uygulanır; profil veya depo başına ayrı değildir.

---

## Dar kapsamlı bir kural ekleyin

GDP Desktop’ta Ayarlar → Otomasyon ve Yürütme (Settings → Automation & Execution) bölümünü açın. İzin Verilen Komutlar (Allowed Commands — Küresel Otomatik Çalıştırma İzin Listesi) ve Engellenen Komutlar (Blocked Commands — Küresel Koşulsuz Engel Listesi) alanlarını bulun.
Her iki liste de mevcut Desktop kurulumunda yerel olarak saklanır ve o kurulumdaki tüm depolara uygulanır. Profil başına ayrı listeler veya depo onayları değildir; bağlantılı başka bir cihaza eşitlendiklerini varsaymayın.

**İzin Verilen Komutlar (Allowed Commands).**

İzin Verilen Komutlar, bir depoya ayrıca Otomatik Çalıştırma (Auto-Run) izni verildikten sonra otomatik çalıştırılabilecek komutları belirler. Liste boşsa ek bir izin filtresi uygulanmaz; aksi halde komut izin verilen başlangıçlardan biriyle eşleşmelidir. Tümünü Çalıştır (Run Everything) veya Hold My Beer etkin olduğunda izin filtresi aşılabilir. Diğer yerel güvenlik ve yürütme kontrolleri yine geçerlidir.

**Engellenen Komutlar (Blocked Commands).**
Engellenen Komutlar, belirsizlik veya hata durumunda yürütmeyi otomatik olarak durduran koşulsuz engel (fail-closed) listesidir. Eşleşen komut başlangıcı tüm depolarda, elle çalıştırma dahil, komutu engeller; izin verilen başlangıçtan önceliklidir ve Hold My Beer açıkken de geçerlidir.

## Kuralları ve güven isteklerini değerlendirin

Her Zaman Çalıştır (Always Run) mevcut komutu veya seçili önerilen kontrolü hemen çalıştırır. GDP, yalnızca başarılı yürütme ve politika doğrulamasından sonra çıkarılan komut başlangıcını Küresel İzin Verilen Komutlar (Global Allowed Commands) listesine ekler. Bu işlem yerel kurulum genelindeki izin listesini değiştirir; tek başına bir depoya Otomatik Çalıştırma (Auto-Run) izni vermez.
Manuel (Manual), Destekli (Assisted), Kapsamlı Otopilot (Scoped Autopilot) ve Hold My Beer ayrı komut listeleri değil, otomasyon profilleridir. Otomatik Çalıştırma (Auto-Run) ve Otomatik Uygulama (Auto-Apply) için kendi depo onayları gerekir. Tümünü Çalıştır (Run All) bekleyen önerilen kontrolleri çalıştırır; Run Everything ise gerekli depo izinleri olan yerlerde gözetimsiz sınırlandırılmış kontrolleri genişleten ayrı bir ayardır.
Gereken en dar komut başlangıcını kullanın. İzin listesi eşleşmesi yalnızca komut listesi kontrolünü karşılar; betiği güvenli hale getirmez veya depo onayını, ağ politikasını, izolasyonu, risk kontrollerini ya da diğer yürütme kısıtlarını aşmaz.

## Kuralları test edin ve sürdürün

İncelediğiniz tek elle komut için Çalıştır’ı (Run), bekleyen önerilen kontroller için Tümünü Çalıştır’ı (Run All) kullanın. Her komutun kendi sonucunu okuyun. Politika tarafından engellenen komut çalıştırılmamıştır; çalıştırma sonrasındaki sıfır dışı çıkış kodu komutun çalıştığını ve hata bildirdiğini gösterir.
Her Zaman Çalıştır (Always Run) bütün önerilen kontrolleri sessizce çalıştıran bir kısayol değildir; seçili komutu veya kontrolü şimdi çalıştırır ve yalnızca başarılı yürütme ile politika doğrulamasından sonra izin başlangıcı ekler.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
