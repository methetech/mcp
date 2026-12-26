# İşlem yetkisini ve sonucu doğrulayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-yetki-ve-kanit/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/gdp-authority-and-evidence/](../../en/help/help-authority-and-evidence.md)  
> **MCP `doc_id`:** `help-authority-and-evidence` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-06

Bağlı istemci iş isteyebilir. GDP Desktop, çalışma alanını ve yerel kuralları değerlendirir. Bilgisayarda ne olduğunu Inspect’ten görebilirsiniz.

---

## İstenen işlemi ve çalışma alanını kontrol edin

Değişiklik istemeden önce cihazı ve çalışma alanını doğrulayın. GDP Desktop’ta seçili depoya ve yamalarla kontrolleri yöneten ayarlara bakın. Hesap erişimi veya bir aracın görünmesi, o işlem için yerel izin verildiği anlamına gelmez.

Bağlantı sunuyorsa inspect_authority, tam bir araç için görünürlüğü, çalışma zamanı yeteneğini, hedefin hazır olmasını, politikayı, onayı ve sonraki bileşenlerin kullanılabilirliğini birbirinden ayırır. Yetkiyi incelemek yetki vermek değildir. Gateway’in olumlu kabul kararı yürütme kaydı değildir; iş yürütülürken yerel sınırlar ve politika hâlâ geçerlidir. Katalogdaki bir aracı koşulsuz erişim olarak görmek yerine inspect_limits ile ilgili bağlantı ve yürütme sınıfının sınırlarını inceleyin.

## Kuyruğu, diff’i ve kontrol sonucunu ayrı okuyun

1. Önerinin bekleyip beklemediğini Incoming Patch Files bölümünden kontrol edin.
2. Uygulama sonucunu okuyun. Etkilenen yolları Uncommitted Changes ve Diff Preview bölümlerinden karşılaştırın. Bazı dosyalar uygulandıysa gelenler arasında nelerin kaldığına bakın.
3. Kontrol sonucunu Inspect terminalinde açın. Komutu ve depoyu doğrulayıp çıkış durumunu ve çıktıyı okuyun.

> İşi gönderdikten sonra bağlantı kesilirse aynı isteği göndermeden önce güncel kuyruğu ve diff’i kontrol edin.

## Hangi işlerin otomatik çalışabileceğini seçin

Scoped Autopilot açıkça depo bazında verdiğiniz izinleri kullanır. Hold My Beer, onaydan sonra onaylı depoların varsayılan davranışını değiştirir. Depo sınırları ve engellenen komut kuralları geçerliliğini korur.

1. Auto-Apply ve Auto-Run kapsamını otomasyon kılavuzundan kontrol edin. Tüm depolarda gözetimsiz işi duraklatmanız gerekirse Emergency Pause All’ı kullanın.

> **Yüzey:** `cross-surface` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-07
