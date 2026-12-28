# GDP ile OpenAI Codex — Yerel Ajan Koordinasyonu ve Kanıt

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/openai/codex  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/openai/codex](../../en/integrations/gdp-with-codex.md)  
> **MCP `doc_id`:** `gdp-with-codex` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

OpenAI Codex oturumlarını GDP MCP araçları, external_agent koordinasyonu, Patch Doctor doğrulaması ve sağlayıcılar arası süreklilikle yerel depolarınızda yönetin.

---

**Yerel Ajan · Yönetilen MCP** — Codex ister MCP üzerinden GDP’yi çağırsın ister GDP yerel Codex’i yönlendirsin; yapısal süreklilik, Patch Doctor güvenliği ve sağlayıcılar arası devirle çalışın.

## Teknik Bağlantı Özeti

- **Yön:** Çift Yönlü · Gelen MCP + Giden external_agent
- **Kanal:** `https://mcp.methe.tech/gdp/mcp ↔ GDP Desktop`
- **Kimlik Doğrulama:** OAuth 2.1 (MCP) + Yerel Politika Modu (external_agent)
- **Yerel Yetki:** Onaylı depo sınırları, Acil Durdurma ve Git yayın kapısı
- **Anahtar GDP Araçları:** `external_agent`, `inspect_task_context`, `checkpoint_context`, `prove_patch`, `request_git_publication`

## Nasıl Çalışır?

### 1. Sıfır Soğuk Başlangıç

ChatGPT, Claude veya Antigravity’den gelen son GDP checkpoint’ini yeni bir Codex oturumuna anında çekin.

### 2. Paralel İş Çakışma Koruması

Codex başka bir ajanla paylaşılan dosyaları düzenlemeden önce aktif kapsam taleplerini ve çalışma kroniğini kontrol edin.

### 3. Tur Bitti ≠ İş Tamamlandı

GDP biten bir Codex turuna körü körüne güvenmek yerine gerçek çalışma ağacı farklarını ve test çıkış kodlarını doğrular.

### 4. Uzaktan Tetiklenen Yerel Codex

Uzak bir istemciden GDP Desktop üzerinden idempotency anahtarları ve olay imleçleriyle sınırlı Codex görevleri başlatın.

## Adım Adım Kurulum

### 1. Codex ve GDP Desktop’ı yerelde doğrulayın

Hedef deponuz Inspect’te onaylı biçimde GDP Desktop’ı açık tutun ve yerel Codex CLI veya uygulamanızın oturumunu doğrulayın.

### 2. Codex’i GDP MCP’ye bağlayın

Codex MCP ayarlarına https://mcp.methe.tech/gdp/mcp adresini ekleyin ve tarayıcı üzerinden OAuth yetkilendirmesini tamamlayın.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. İsteğe bağlı: external_agent ile Codex’i keşfedin

Bağlı başka bir yapay zekadan (örneğin ChatGPT veya Claude) GDP’nin yerel Codex çalışma zamanını keşfetmesini isteyin ve oturum açmadan önce izin kapsamını inceleyin.

## Örnek Başlangıç İstemleri

- **Kayıtlı göreve Codex’te devam:** "Bu depo için inspect_task_context ve discover_contexts araçlarını çağır; düzenleme yapmadan önce son GDP checkpoint’inden devam et."
- **İnceleme için checkpoint kaydet:** "Değişen dosyaları ve kontrol sonuçlarını doğrula; ardından Claude’un bağımsız inceleme yapabilmesi için GDP checkpoint’i kaydet."

## Araçlar Arası Devir (Handoff) Senaryoları

### Codex → ChatGPT (Durum ve Mobil İnceleme)
- **Akış:** Codex dalı tamamlar → checkpoint_context → ChatGPT uzaktan inceler
- Masadan kalkarken doğrulanmış diff özetini, kontrol çıktılarını ve açık soruları ChatGPT üzerinden erişilebilir tutun.

### Codex → Claude Code (Çapraz Ajan Denetimi)
- **Akış:** Codex yama hazırlar → GDP Kanıt ve Süreklilik → Claude Code denetler ve sertleştirir
- Aynı depoda iki bağımsız kodlama ajanını çakışma veya bağlam kaybı olmadan ardışık çalıştırın.

## Yerel Güvenlik ve Yetki Sınırları

- GDP, Codex kurulumu yapmaz ve OpenAI abonelik kimlik bilgilerinizi yönetmez.
- Her external_agent oturumu kesin session_id, çalışma zamanı nesli ve idempotency anahtarı gerektirir.
- Acil Durdurma ve engellenen komut listeleri makinenizde daima geçerlidir.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. OpenAI ile bağlantılı değildir.

## Sıkça Sorulan Sorular

Codex’i GDP MCP’ye bağlama, yerel Codex oturumlarını external_agent ile yönetme, çalışma alanı kapsam koruması ve sağlayıcılar arası devir hakkında sorular.

### Codex, GDP ile hangi iki yönde çalışır?

Gelen yönde Codex, https://mcp.methe.tech/gdp/mcp üzerinden MCP istemcisi olarak bağlanıp checkpoint okur, kapsam koordine eder ve yamaları kanıtlar. Giden yönde ise GDP Desktop, başka bir yapay zekadan gelen istekle yerel Codex oturumlarını external_agent üzerinden keşfedip yönetebilir.

### Codex bağlantısında OAuth ekranında doğru istemci kimliği nasıl görünür?

Codex’i her zaman https://mcp.methe.tech/gdp/mcp uç noktasına standart OAuth MCP keşfiyle bağlayın. GDP OAuth geçidi Codex istemci üstverisini doğrudan tanır ve onay öncesinde Codex kimliğini açıkça gösterir.

### GDP, Codex’in IDE’deki commitlenmemiş düzenlemelerimi ezmesini nasıl önler?

Codex düzenleme öncesinde inspect_workspace_coordination ve inspect_workspace_chronicle araçlarını kontrol edebilir; GDP Desktop ise değişen her dosyayı Inspect’te geri alma geçmişi ve seçici Git yayınıyla sunar.

### Codex turunun bitmesi GDP tarafından otomatik doğrulama sayılır mı?

Hayır. GDP sözleşmesinde tamamlanan bir tur tek başına başarı kanıtı değildir. Bir görevi tamamlandı saymadan veya yayımlamadan önce gerçek git farkları, testler ve çıkış kodları GDP üzerinden doğrulanır.

### Bir Codex isteği zaman aşımına uğrarsa aynı işin iki kez çalışması nasıl engellenir?

external_agent gönderimleri kesin idempotency_key, session_id ve expected_runtime_generation alanları taşır. Yanıt gecikirse GDP körü körüne yeni yazma başlatmak yerine mevcut işlemin durumunu uzlaştırır.

### Codex, Claude veya Antigravity’de başlamış bir göreve devam edebilir mi?

Evet. GDP checkpoint’leri sağlayıcıdan bağımsız Task/Lane kaydında tutulduğu için Codex discover_contexts ve resume_context ile Claude, ChatGPT, Gemini veya Antigravity’de başlamış işi devralabilir.

### Codex’i yalnızca tek bir depoyla veya adım adım onayla sınırlandırabilir miyim?

Evet. GDP Desktop depo bazlı onay ve açık harici ajan izin modları (her işlemde onay, yalnızca seçili depo veya tüm onaylı depolar) uygular.

### GDP yerel Codex CLI kurulumumun yerini mi alır?

Hayır. Codex kendi OpenAI hesabınızla bilgisayarınızda kurulu kalır; GDP bunun etrafında süreklilik, kanıt ve yerel politika kontrolü sağlar.

### Commit öncesinde Codex’in neleri değiştirdiğini nasıl incelerim?

GDP Desktop Inspect sekmesinde dosya farklarını inceleyebilir, kontrol çıktılarını doğrulayabilir, gerekirse parçaları düzenleyip yalnızca istediğiniz yolları seçici olarak yayımlayabilirsiniz.

### Çalışan bir Codex external_agent oturumunu anında durdurabilir miyim?

Evet. Aktif turu GDP üzerinden iptal edebilir veya GDP Desktop’taki Acil Durdurma ile yerel ajan çalışmasını anında kesebilirsiniz.
