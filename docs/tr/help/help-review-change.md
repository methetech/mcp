# Gelen yamayı Inspect’te inceleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/onerilen-degisikligi-inceleme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/review-a-proposed-change/](../../en/help/help-review-change.md)  
> **MCP `doc_id`:** `help-review-change` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-07

GDP Desktop’ta doğru depo sekmesini açın ve yamanın gelen iş kuyruğundan çalışma ağacına geçişini takip edin.

---

## Doğru depoyu açın ve diff’i inceleyin

1. Inspect’te hedef deponun sekmesini seçin. Çalışma ağacında önceden yapılmış değişiklikleri Uncommitted Changes altında kontrol edin.
2. Önerilen yamayı Incoming Patch Files altında bulun. Dosya yollarını ve değişiklikleri okuyun. Başka bir depo seçiliyse önce doğru sekmeye geçin.
3. Kendi yamanızı yapıştırıyorsanız Yama Girişi (Patch Input) alanını kullanın. Uygula (Apply) seçeneğinden önce yerel Windows arayüzünde Yama Girişi’ne sağ tıklayıp Patch Doctor Ön Denetimi (Run Patch Doctor / Preflight Check) seçeneğini çalıştırın ve sonucu inceleyin. Patch Doctor yalnızca Yama Girişi içeriğini okur; depo dosyalarına yazmaz.

## İncelediğiniz değişikliği uygulayın

1. İncelediğiniz yamanın tamamı için Apply’ı kullanın. Yalnızca belirli gelen dosyaları uygulamak için ilgili satırları seçin, sağ tıklayın ve native Windows arayüzünde Apply Selected File(s) komutunu kullanın.
2. Alt durum çubuğunda sonucu ve varsa anlık görüntü kimliğini okuyun. İşlem başarısızsa tekrar denemeden önce hataya bakın.

> Gelen yama bir öneridir. Seçili yolları uygulamak çalışma ağacında yalnızca o seçili parçayı değiştirir. Yamanın geri kalanı bu işlemle tamamlanmaz.

Gelen kaydı reddetmek, diske yazılmış değişikliği geri almaktan farklıdır. Reddet (Reject) yalnızca kuyruk kaydını günceller; önceden uygulanan dosyaları geri almaz. Yamanın bir bölümü reddetmeden önce uygulanmışsa bu dosyaları inceleyin ve geri almanız gerekiyorsa ayrı geri alma (rollback) ya da bilinçli düzeltme akışını kullanın.

## Neyin değiştiğini ve hangi kontrolün geçtiğini doğrulayın

1. Değişen dosyaları Uncommitted Changes altında açıp Diff Preview’u okuyun. Yalnızca seçili dosyaları uyguladıysanız gelenler arasında nelerin kaldığını kontrol edin.
2. Değişiklik doğrulama gerektiriyorsa çalıştırılan komutu ve çıkış durumunu sonuçtan okuyun. Yama uygulanmış olsa bile önerilen kontrol hâlâ kuyrukta olabilir.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- GDP Desktop İncele’de herhangi bir farka veya gelen yamaya sağ tıklayıp **Patch Doctor (Ön Kontrol)** çalıştırabilir, seçili dosyaları uygulayabilir veya reddedebilirsiniz — aynı incelemeyi GDP Web’de de yapabilirsiniz (sağa kaydırın).

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- Gelen yamalar, GDP Web İncele ekranında Patch Doctor çalıştırıp Uygula diyene kadar (veya sınırlı otomasyon politikası izin verene kadar) Mac’inizde kuyrukta bekleyen (henüz uygulanmamış — `queued=true, applied=false`) durumda kalır.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux düğümünüzdeki gelen farkları inceleyin, çevrimdışı Patch Doctor ön doğrulamasını çalıştırın ve dosya yazımlarını doğrudan GDP Web İncele ekranından onaylayın veya reddedin.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
