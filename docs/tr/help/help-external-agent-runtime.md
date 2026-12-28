# Harici kodlama ajanlarıyla çalışın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/harici-kodlama-ajanlariyla-calismak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/work-with-external-coding-agents/](../../en/help/help-external-agent-runtime.md)  
> **MCP `doc_id`:** `help-external-agent-runtime` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

GDP, yetkili Windows, macOS veya Linux düğümünüz üzerinden desteklenen yerel kodlama ajanı oturumlarına köprü olur. Oturum oluşturmadan veya mesaj göndermeden önce çalışma zamanını ve etkin izinleri kontrol edin.

---

## Yerel ajan çalışma zamanını keşfedin

Hesaba bağlı bağlantınız `external_agent` aracını sunuyorsa asistandan seçili deponuz için çalışma zamanlarını keşfetmesini isteyin. Node'un uygulama kodu Antigravity, Codex, Gemini CLI, Claude Code ve Ollama çalışma zamanlarını tanır; her çalışma zamanı ve eylem için kurulum ve uygunluk keşif sonucu ile doğrulanmalıdır. OpenCode ve `other` şemada yer alsa da bu Node üzerinde çalışan bir adaptör oldukları doğrulanmış değildir.

Çalışma zamanı barındırılan model aboneliğini değil yerel ajan ortamını tanımlar; GDP eksik araçları kurmaz veya yerel sağlayıcı oturumunuzun etkin olduğunu garanti etmez. Çok turlu bir kodlama ajanı yerine yalnızca doğrudan tek turlu yerel model çıkarımı istiyorsanız, bunun yerine yerel Ollama loopback uç noktasına açık gizlilik denetimleriyle erişen `local_model` (`local.inference.v1`) yeteneğini kullanın.

## Oturumu ve izin kapsamını seçin

Doğru GDP cihazını ve depoyu doğrulayın. Asistandan yetkili mevcut bir oturumu seçmesini veya açık hedefi, sınırlı dosya yolları ve kabul ölçütleri olan yeni bir oturum oluşturmasını isteyin. `create_session` ile çalışma zamanını ve depoyu açıkça seçin; oturum ayrı bir başlığa ve destekleniyorsa yerel IDE veya CLI konuşma görünürlüğüne sahip olabilir.

Keşif sonucundaki etkin harici ajan politikasını inceleyin. Her işlem için onay, seçili depoda otomatik çalışma veya tüm onaylı depolarda otomatik çalışma seçeneklerinden yalnızca amaçlanan ve izin verilen kapsamı seçin. İzni genişletmek ya da hatırlatmak için yerel operatör onayı gerekebilir. Acil duraklatma (Emergency Pause), engellenen komutlar ve onaylı depo sınırları her zaman geçerlidir. Ajan istemine asla kimlik bilgisi veya özel hesap token’ı koymayın.

## Doğru oturumu izleyin ve mesaj gönderin

Keşif veya oluşturma işleminin döndürdüğü tam `session_id` değerini kullanın. `observe` mevcut yeni olayları okur; `await` belirli bir süre içinde yeni olayları veya etkin turun tamamlanmasını bekleyebilir. Tüm oturumu tekrar okumamak için döndürülen olay imlecini kullanın. Codex ve Antigravity için V2, yetkili yerel profillerdeki oturum geçmişini salt okunur indeksler; başlık, zaman, mesaj sayısı, yayımlanan özet ve maskelenmiş araç/komut zaman çizelgesini yeni mesaj göndermeden okuyabilir.

Yeni talimat göndermek veya çalışan turu iptal etmek için GDP tam oturum kimliğini ve güncel çalışma zamanı neslini kullanır. Çalışma zamanı yeniden başlatıldıysa yeni talimat göndermeden önce oturumu yeniden keşfedin. Mesaj gönderme isteği bir idempotency anahtarı da taşır. Yanıt zaman aşımına uğradı diye kabul edilmiş olabilecek bir mesajı yeni görev olarak yinelemeyin.

## Çalışmayı kurtarın ve doğrulayın

Oturumun oluşturulması, mesajın kabul edilmesi veya ajan turunun tamamlanması, istenen değişikliğin başarıyla gerçekleştiğinin kanıtı değildir. Tur hata, iptal veya eksik işle sonuçlanabilir. Son durumu ve ilgili kullanılabilir çıktıyı okuyun.

GDP Desktop **Inspect** veya **[GDP Web](https://gdp.methe.tech)** üzerinden gerçek depo değişikliklerini, doğrulama komutlarını ve çıkış durumlarını inceleyin. Değişen yolların görevle eşleştiğini doğrulayın, depodaki diğer işleri koruyun ve yalnızca amaçlanmış ve izin verilmişse Git yayını isteyin. Ajan başarısız olursa doğrulanmış ilerlemeyi koruyun, tam oturumun sonucunu netleştirin ve aynı oturuma devam etmeye veya yeni bir sınırlı görev devretmeye karar verin.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
