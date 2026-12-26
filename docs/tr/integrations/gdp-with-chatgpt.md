# ChatGPT ile GDP — Resmî Eklenti ve Yerel Depo Kontrolü

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/openai/chatgpt  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/openai/chatgpt](../../en/integrations/gdp-with-chatgpt.md)  
> **MCP `doc_id`:** `gdp-with-chatgpt` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

ChatGPT’yi onaylı Git Diff Patcher eklentisi veya yönetilen MCP uç noktasıyla yerel Git depolarınıza bağlayın; GDP Desktop politikası ve doğrulanabilir farklarla çalışın.

---

**Resmî Eklenti · Yönetilen MCP** — Onaylı ChatGPT eklentisi veya özel MCP üzerinden ChatGPT’yi yerel depolarınız için doğrulanabilir bir çalışma ortağına dönüştürün; yerel onay hep sizde kalsın.

## Teknik Bağlantı Özeti

- **Yön:** Gelen · HTTPS Üzerinden Yönetilen MCP
- **Kanal:** `https://mcp.methe.tech/gdp/mcp`
- **Kimlik Doğrulama:** OAuth 2.1 + Me the Tech hesabı veya Desktop bağlantısı
- **Yerel Yetki:** GDP Desktop Inspect (her yazmayı yerel politika denetler)
- **Anahtar GDP Araçları:** `inspect_task_context`, `read_files`, `submit_patch`, `prove_patch`, `checkpoint_context`
- **ChatGPT Eklentisinde Açın:** https://chatgpt.com/apps/git-diff-patcher-bridge/asdk_app_6a11f8d088cc8191b6b6abf3eea51778 (Onaylı ChatGPT Eklentisi — doğrudan mcp.methe.tech/gdp/mcp uç noktasına bağlanır)

## Nasıl Çalışır?

### 1. Her Yerden Depo İnceleme

GDP Desktop bilgisayarınızda çevrimiçiyken tarayıcıdan veya mobilden dosyaları, git durumunu ve farkları okuyun.

### 2. Doğrulanmış Yama Önerisi

ChatGPT kopyala-yapıştır kod blokları yerine Patch Doctor üzerinden doğrulanmış unified diff önerir.

### 3. Gözlemlenebilir Test Çıktıları

Testler önerin ve yerel makinenizin kaydettiği gerçek çıkış kodları ile komut çıktılarını inceleyin.

### 4. Her Ajana Checkpoint Devri

Görev durumunu checkpoint_context ile kaydedip Codex, Antigravity veya Claude Code’da hemen devam edin.

## Adım Adım Kurulum

### 1. GDP Desktop’ı açın ve depoyu onaylayın

Windows’ta GDP Desktop’ı başlatın, Git deponuzu Inspect’te açın ve yerel politika modunuzu doğrulayın.

### 2. Resmî eklentiyi veya MCP adresini bağlayın

ChatGPT Eklentileri’nden Git Diff Patcher’ı açın (veya uygun çalışma alanlarında özel MCP sunucusu olarak https://mcp.methe.tech/gdp/mcp adresini ekleyin) ve tarayıcı OAuth adımını tamamlayın.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. Cihazı seçin ve önce salt okunur doğrulayın

Sohbette Git Diff Patcher’ı etkinleştirin, kesin Desktop düğümü ile çalışma alanını seçin ve salt okunur bir git durumu sorgusuyla başlayın.

## Örnek Başlangıç İstemleri

- **İlk güvenli kontrol:** "Bağlı GDP cihazlarımı listele, aktif çalışma alanımı seç ve hiçbir dosyayı değiştirmeden güncel git durumunu özetle."
- **Devir için checkpoint kaydı:** "Doğrulanmış bulgularımızı, ilgili dosya yollarını ve Codex için kesin sonraki adımı içeren bir GDP checkpoint’i kaydet."

## Araçlar Arası Devir (Handoff) Senaryoları

### ChatGPT → Codex (Aynı OpenAI Hattı)
- **Akış:** ChatGPT kapsamı çıkarır → checkpoint_context → Codex yerelde uygular
- Mimariyi ve farkları ChatGPT’de planlayın; ardından hızlı yerel dal düzenlemeleri için aynı şeridi Codex’e devredin.

### ChatGPT → Antigravity (Sağlayıcılar Arası)
- **Akış:** ChatGPT analiz eder → GDP Süreklilik → Antigravity tamamlar ve kanıtlar
- Deponuzu sıfırdan anlatmadan ChatGPT web sohbetinden Antigravity IDE/CLI çalışma alanına geçin.

## Yerel Güvenlik ve Yetki Sınırları

- Yetkilendirme tek başına depo seçmez ve Inspect onayını atlamaz.
- Yazma yetkili özel MCP eklentileri ChatGPT planınıza ve çalışma alanı rolünüze bağlıdır.
- Git commit ve push her zaman GDP Desktop’ta ayrı yerel adımlar olarak kalır.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. OpenAI ile bağlantılı değildir.

## Sıkça Sorulan Sorular

Resmî ChatGPT eklentisi, özel MCP kurulumu, OAuth oturumu, plan sınırları ve güvenli yerel depo kontrolü hakkında pratik sorular.

### Resmî ChatGPT eklentisini mi yoksa Add custom MCP server yolunu mu kullanmalıyım?

Erişebiliyorsanız doğrudan ChatGPT Eklentileri’ndeki onaylı Git Diff Patcher eklentisiyle başlayın; manuel ayar gerektirmeden https://mcp.methe.tech/gdp/mcp adresine bağlanır. Özel uygulamaları yöneten Business, Enterprise veya Edu çalışma alanlarında yöneticiler aynı uç noktayı Add custom MCP server ile de ekleyebilir.

### Yetkilendirme yaptığım halde ChatGPT neden GDP bağlı değil diyebilir?

OAuth yalnızca ChatGPT hesabınızı GDP geçidine bağlar; depo işlemleri için Windows bilgisayarınızda GDP Desktop’ın çevrimiçi olması ve en az bir deponun Inspect’te açılıp onaylanması gerekir. Araçlar eski görünüyorsa ChatGPT’de araç keşfini yenileyin.

### ChatGPT sabit diskimdeki tüm klasörleri okuyabilir mi?

Hayır. ChatGPT yalnızca GDP Desktop Inspect içinde açıkça açıp onayladığınız depolarla etkileşebilir. Bilgisayarınızdaki diğer tüm klasörler görünmez ve erişilemez kalır.

### ChatGPT dosyaları bozmadan kod değişikliğini nasıl uygular?

ChatGPT yapısal yamaları submit_patch ve doctor_patch üzerinden gönderir. Patch Doctor yazma öncesi dosya durumunu ve hunk bağlamını doğrular; GDP Desktop ise uygulanan her değişiklik için geri alma geçmişi tutar.

### ChatGPT’den gelen her yamayı tek tek manuel onaylayabilir miyim?

Evet. GDP Desktop’ı Approval moduna aldığınızda gelen her yama ve terminal kontrolü diske dokunmadan önce Inspect’te açık onayınızı bekler.

### Windows bilgisayarım evde açıkken telefonumdaki ChatGPT’den depomu kontrol edebilir miyim?

Evet. Windows GDP Desktop düğümünüz çevrimiçi olduğu ve seçtiğiniz yerel politika izin verdiği sürece mobil ChatGPT’den depolarınızı inceleyip görev kuyruklayabilirsiniz.

### ChatGPT Pro hesabımda özel MCP sunucusunda neden yalnızca okuma/getirme araçları göründü?

OpenAI, web üzerinde tam yazma yetkili özel MCP sunucusu izinlerini şu anda belirli çalışma alanı planlarına (Business, Enterprise, Edu gibi) bağlamaktadır. Güncel plan kapsamı için OpenAI kılavuzunu kontrol edin veya açık olan hesaplarda resmî eklenti akışını kullanın.

### ChatGPT’de yürüttüğüm bir oturumu Codex veya Antigravity’ye nasıl aktarırım?

ChatGPT’den güncel hedefi, doğrulanmış değişiklikleri ve sonraki adımı checkpoint_context ile kaydetmesini isteyin. Ardından Codex veya Antigravity’yi açıp aynı depoda resume_context çağırın.

### GDP depo kodlarımı OpenAI modellerini eğitmek için gönderir mi?

GDP yalnızca etkin sohbetinizdeki araç çağrılarının istediği kesin dosyaları veya farkları döndürür. Veri saklama ve eğitim ayarları tamamen sizin kendi OpenAI hesap veya çalışma alanı gizlilik politikanıza tabidir.

### ChatGPT’nin bilgisayarıma erişimini nasıl keserim?

Bağlı oturumları istediğiniz zaman Me the Tech profilinizden veya GDP Desktop Connections ekranından iptal edebilir, yerel yürütmeyi ise GDP Desktop’taki Acil Durdurma ile anında durdurabilirsiniz.
