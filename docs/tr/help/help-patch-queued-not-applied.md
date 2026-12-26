# Yama kuyrukta ama henüz uygulanmadı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/patch-kuyruga-alindi-ama-uygulanmadi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/patch-is-queued-but-not-applied/](../../en/help/help-patch-queued-not-applied.md)  
> **MCP `doc_id`:** `help-patch-queued-not-applied` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-06

GDP Desktop’ta hedef depoyu açın. Yamanın Incoming Patch Files bölümünden çalışma ağacına nasıl geçtiğini kontrol edin.

---

## Kuyruktaki yamayı bulun

1. Inspect’te yamayı alan depoyu seçin. Öneriyi Incoming Patch Files bölümünde arayın.
2. İstemci yamanın kuyruğa alındığını söylediyse bunu bir teslim sonucu olarak okuyun. Dosyaların değiştiğini söylemeden önce uygulama sonucunu ayrıca kontrol edin.

## Depoyu ve uygulama ayarını kontrol edin

1. Yama bekliyorsa dosyalarını ve diff’i inceleyin. Elle onay kullanıyorsanız değişikliği yazmaya hazır olduğunuzda Apply’ı seçin.
2. Otomatik uygulama bekliyorsanız Inspect’te o deponun Auto-Apply ayarına bakın. Settings altında Automation & Execution bölümünden etkin profili ve Emergency Pause All durumunu kontrol edin.
3. Yalnızca bu yamayı elle uygulayacaksanız mevcut onay ayarınızı koruyabilirsiniz.

## Gerçekte neyin değiştiğini kontrol edin

1. Durum çubuğundaki uygulama sonucunu okuyun. Uncommitted Changes altında etkilenen dosyaları açın ve diff’i önerilen değişiklikle karşılaştırın.
2. Yalnızca bazı dosyalar uygulandıysa gelenler arasında hangilerinin kaldığını kontrol edin. Varsa doğrulama sonucunu ayrıca okuyun.

## Tekrar göndermeden önce durumu doğrulayın

1. Bağlantı zaman aşımına uğradıysa veya hata bildirdiyse önce Incoming Patch Files ile güncel diff’e bakın. Döndürüldüyse asıl gelen yama kimliğini veya yetenek işlem kimliğini saklayın. Varsa inspect_operation kullanın; bulut zaman aşımında işlem doğrulama kılavuzundaki tam düğüm kapsamlı kayıt sorgusunu izleyin. Sonuç bulunamaması isteğin hiç gerçekleşmediğini kanıtlamaz.
2. Yama hâlâ bekliyorsa mevcut kayıtla devam edin. Durum çubuğu uygulama hatası gösteriyorsa reddedilen yama kılavuzundaki adımları izleyin.

> **Yüzey:** `desktop` · **Kategori:** `troubleshooting` · **Kaynak Doğrulama:** 2026-12-07
