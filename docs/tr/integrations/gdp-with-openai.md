# GDP ile OpenAI — ChatGPT ve Codex için Yerel Kontrol

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/openai  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/openai](../../en/integrations/gdp-with-openai.md)  
> **MCP `doc_id`:** `gdp-with-openai` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

ChatGPT’yi resmî GDP eklentisi veya yönetilen MCP ile bağlayın; OpenAI Codex oturumlarını GDP Desktop onayı, Patch Doctor ve sağlayıcılar arası süreklilikle yönetin.

---

ChatGPT’nin erişimini Codex’in yerel hızıyla birleştirin; tek GDP Desktop politikası, doğrulanmış farklar ve diğer yapay zekalara kesintisiz devirle çalışın.

Resmî ChatGPT Eklentisi, Yönetilen MCP ve Yerel Codex Çalışma Zamanı

## Bağlantı Modları

- Resmî ChatGPT Eklentisi
- Yönetilen OAuth MCP
- Yerel Codex Köprüsü

## Bir yamayı yayına hazırlayın

### Kapsamı ChatGPT’de belirleyin

Onaylı depoyu inceleyin. Etkilenen dosyaları ve doğrulama için gereken testleri GDP’ye kaydedin.

### Yamayı Codex’te test edin

Göreve Codex’te devam edin, GDP’de değişiklikleri inceleyin ve etkilenen dosyalar için testleri çalıştırın.

### Yayımlanacak dosyaları seçin

Test sonuçlarını inceleyin. Git yayını istemeden önce dosyaları ve hedef dalı seçin.

## ChatGPT ↔ Codex Köprüsü

Özellik analizini veya hata araştırmasını ChatGPT’de başlatın, kesin kapsamı GDP’de checkpoint olarak kaydedin ve yama döngüsünü yerelde Codex ile tamamlayıp tüm kanıtları GDP Desktop’ta doğrulayın.

- **ChatGPT:** Planlama, analiz ve uzak inceleme (`gdp-with-chatgpt`)
- **GDP Desktop ve Süreklilik:** `checkpoint_context`, `doctor_patch`, `prove_patch`
- **Codex:** Yerel dal düzenleme ve test koşumu (`gdp-with-codex`)

## Ürün ve Araç Sayfaları

- **ChatGPT** (`gdp-with-chatgpt`): Canlı ChatGPT eklentisi veya özel MCP ile bağlanıp depoları inceleyin, doğrulanmış yamalar hazırlayın ve görev devredin. — https://mcp.methe.tech/gdp/ile/openai/chatgpt
- **Codex** (`gdp-with-codex`): Codex’i GDP MCP’ye bağlayın veya yerel Codex oturumlarını Patch Doctor ve kanıt akışıyla GDP Desktop’tan koordine edin. — https://mcp.methe.tech/gdp/ile/openai/codex

> GDP, Me the Tech tarafından geliştirilen bağımsız bir üründür; OpenAI ile bağlantılı değildir ve OpenAI tarafından desteklenmez. OpenAI, ChatGPT ve Codex ilgili sahiplerinin ticari markalarıdır.

## Sıkça Sorulan Sorular

ChatGPT ve OpenAI Codex’i GDP’ye bağlama, resmî eklenti ile özel MCP farkı, plan uyumluluğu ve OpenAI dışına görev devri hakkında sık sorulan sorular.

### ChatGPT ve Codex, GDP içinde birbirini nasıl tamamlar?

ChatGPT uzak planlama, mobil inceleme, mimari değerlendirme ve doğrulanmış farkları her yerden kontrol etmek için güçlüdür. Codex ise yerel dal üzerinde hızlı uygulama ve test döngüleri için öne çıkar. GDP ikisini aynı Task, Lane ve yerel politika altında birleştirir.

### GDP’nin onaylı resmî bir ChatGPT eklentisi var mı?

Evet. Git Diff Patcher, ChatGPT Eklentileri’nde yayındadır ve OAuth 2.1 ile doğrudan https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır. Uygun Business, Enterprise ve Edu çalışma alanlarında özel MCP sunucusu olarak da eklenebilir.

### ChatGPT’de GDP kullanmak için Developer Mode açmam gerekiyor mu?

Hayır. Ne onaylı ChatGPT eklentisinde ne de standart özel MCP sunucu eklentisi akışında Developer Mode açmanız gerekir.

### ChatGPT planlarına göre MCP yetkileri değişiyor mu?

Evet, erişim kapsamı OpenAI’ın plan bazlı eklenti ve MCP kurallarına bağlıdır. Web üzerinde tam yazma yetkili özel MCP sunucuları çalışma alanı planına ve yönetici rolüne bağlıdır; canlı ChatGPT eklentisi ise eklentilerin açık olduğu hesaplarda en doğrudan başlangıç yolunu sunar.

### GDP yerel Codex CLI veya uygulama oturumlarımı yönetebilir mi?

Evet. Hesaba bağlı bağlantınız external_agent aracını sunduğunda ve Windows makinenizde Codex kurulu ve uygun durumda olduğunda, GDP Desktop açık izin politikanız altında sınırlı yerel Codex oturumlarını keşfedip yönetebilir.

### ChatGPT’de başlattığım bir düzenlemeye Codex’te nasıl devam ederim?

ChatGPT’den checkpoint_context ile ilgili dosya yollarını ve sonraki adımı içeren yapısal bir checkpoint kaydetmesini isteyin. Codex’te inspect_task_context ve resume_context çağrıldığında doğrulanmış görev durumu doğrudan devralınır.

### Codex’te yaptığım işi ikinci bir göz için Claude veya Antigravity’ye devredebilir miyim?

Evet. GDP checkpoint’leri ve kanıt kayıtları sağlayıcıdan bağımsızdır. Uygulamayı Codex’te tamamlayıp farkları ve test çıktılarını anında Claude, Claude Code, Gemini veya Antigravity ile denetleyebilirsiniz.

### GDP benim OpenAI API anahtarımı veya ChatGPT şifremi görür mü?

Asla. OpenAI kimlik doğrulamanız tamamen OpenAI uygulamaları ve CLI içinde kalır. GDP yalnızca kendi OAuth 2.1 oturumunu ve yerel GDP Desktop yetkilendirmesini yönetir.

### Codex, GDP Desktop’ın engellenen komutlarını veya Acil Durdurma’yı aşabilir mi?

Hayır. GDP Desktop üzerinden yürütülen veya external_agent ile koordine edilen her işlem onaylı depo sınırlarına, engellenen komut listesine ve Acil Durdurma kuralına uymak zorundadır.

### Codex testleri geçtikten sonra bile Git yayını neden ayrı bir adımdır?

Testlerin geçmesi ile uzak dala commit göndermek farklı risk sınırlarıdır. GDP, hiçbir değişikliğin sessizce yayımlanmaması için Git commit ve push yetkisini yerel Desktop onayında ayrı tutar.
