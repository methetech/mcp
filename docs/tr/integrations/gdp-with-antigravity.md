# GDP ile Antigravity — Ajan Destekli IDE ve CLI Kontrol Düzlemi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/antigravity  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/antigravity](../../en/integrations/gdp-with-antigravity.md)  
> **MCP `doc_id`:** `gdp-with-antigravity` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

GDP Antigravity eklentisini GitHub’dan kurun. OAuth ile bağlanın; görev sürekliliği, Agora koordinasyonu, çoklu düğüm yönlendirmesi ve doğrulanabilir Git yayınıyla çalışın.

---

**GitHub eklentisi · Yönetilen MCP** — Antigravity IDE ve CLI’ı görev sürekliliği, Agora çalışma alanı koordinasyonu ve doğrulanabilir Git yayınıyla birleştirmek için Me the Tech’in bağımsız GDP eklentisini GitHub’dan kurun.

## Teknik Bağlantı Özeti

- **Yön:** Çift Yönlü · Doğal MCP Eklentisi + external_agent Çalışma Zamanı
- **Kanal:** `https://mcp.methe.tech/gdp/mcp ↔ GDP Desktop`
- **Kimlik Doğrulama:** OAuth 2.0 (PKCE) + GDP hesabı
- **Yerel Yetki:** Yerel Git yetkisi, Agora kapsam kayıtları ve kanıt fişleri
- **Anahtar GDP Araçları:** `inspect_task_context`, `checkpoint_context`, `inspect_workspace_chronicle`, `prove_patch`, `request_git_publication`
- **GitHub’da eklentiyi açın:** https://github.com/methetech/gdp-agy (Me the Tech tarafından GitHub’da herkese açık olarak yayımlanır. Bağımsız bir entegrasyondur; Google tarafından onaylanmış veya desteklenmiş değildir.)

## Nasıl Çalışır?

### 1. Anında Çoklu Depo Oryantasyonu

inspect_task_context ve list_gdp_nodes ile Antigravity aktif şeritleri, kapsamları ve uzak cihazları anında görsün.

### 2. Agora ve Paralel Çalışma Uyumu

Çalışma alanı koordinasyonu ve kronik kayıtlarıyla ekip arkadaşlarınızın veya paralel ajanların düzenlemelerini koruyun.

### 3. İddia ≠ Kanıt Disiplini

Tamamlandı demeden önce Antigravity’nin yerel çıktısını GDP’nin kanıt yükümlülükleri ve işlem kayıtlarıyla sınayın.

### 4. Cihazlar ve Yapay Zekalar Arası Süreklilik

Uzun Antigravity oturumlarını GDP’ye kaydedin; ChatGPT, Codex, Claude veya yeni bir Antigravity oturumu kaldığı yerden devam etsin.

## Adım Adım Kurulum

### 1. GitHub’dan kurun

Antigravity CLI (agy) kuruluysa aşağıdaki komutla Git Diff Patcher eklentisini doğrudan herkese açık depodan kurun.

```text
agy plugin install https://github.com/methetech/gdp-agy
```

### 2. GDP hesabınıza giriş yapın

İstendiğinde ya da /plugin veya /mcp üzerinden Sign in / Authenticate seçeneğini açın ve tarayıcınızda OAuth 2.0 (PKCE) işlemini tamamlayın. Eklenti, yönetilen GDP MCP uç noktasına bağlanır.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. Oturum açın ve erişimi doğrulayın

Antigravity CLI, App, IDE veya Remote Agents’ta bir sohbet başlatın. Demoyu keşfedin ya da yetkili cihaz ve çalışma alanlarınızı bulun. Gerçek depo işlemleri için bağlı GDP Desktop veya GDP Node ve yerel izin gerekir.

## Örnek Başlangıç İstemleri

- **Koordineli göreve başla:** "Önce inspect_task_context ve inspect_workspace_chronicle çağır; dosya değiştirmeden güvenli düzenleme kapsamımızı çıkar."
- **Checkpoint al ve yayına hazırla:** "Doğrulama kontrollerini çalıştır, değişen dosyaları kanıtla ve Git yayını istemeden önce GDP checkpoint’i kaydet."

## Araçlar Arası Devir (Handoff) Senaryoları

### Antigravity → Gemini (Derin Analiz Döngüsü)
- **Akış:** Antigravity kanıt toplar → checkpoint_context → Gemini sentezler
- Yoğun derleme günlüklerini, test izlerini ve farkları geniş bağlam teşhisi için Gemini’a aktarıp bulguları geri alın.

### Antigravity → Codex (Paralel veya Devam)
- **Akış:** Antigravity checkpoint alır → GDP Şeridi ve Kapsam → Codex güvenle devam eder
- Bağımsız modülleri ayırın veya aktif bir görevi doğrulama durumunu kaybetmeden Antigravity ile Codex arasında devredin.

## Yerel Güvenlik ve Yetki Sınırları

- Antigravity kendi editör ve terminal araçlarını kullanmaya devam eder. GDP ortak görev sürekliliği, kanıt ve çoklu düğüm yönlendirmesi ekler.
- İlgisiz yerel değişiklikler korunur; Git yayını açık onayla yapılır.
- GDP üzerinden yönlendirilen harici Antigravity oturumları yerel politikaya ve Acil Durdurma’ya uyar.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile bağlantılı değildir.

## Sıkça Sorulan Sorular

Antigravity IDE ve CLI’ı GDP’ye bağlama, Agora koordinasyonu, çoklu düğüm yönlendirmesi, kanıt zorunluluğu ve sağlayıcılar arası devir hakkında sorular.

### GDP, Antigravity IDE ve CLI’ı nasıl tamamlar?

Antigravity hızlı yerel ajan düzenlemesi ve terminal yürütmesi sunarken; GDP oturumlar arası Task/Lane sürekliliği, Agora çalışma alanı koordinasyonu, kanıt doğrulaması, çoklu düğüm yönlendirmesi ve kontrollü Git yayını için ortak kontrol düzlemi olur.

### Antigravity’yi GDP’ye nasıl bağlarım?

Halka açık GDP eklentisini agy plugin install https://github.com/methetech/gdp-agy ile kurup tarayıcıda OAuth (PKCE) yetkilendirmesini tamamlayın. Elle MCP kurulumu için https://mcp.methe.tech/gdp/mcp kullanılır. Hesaba bağlı süreklilik çevrimiçi cihaz olmadan çalışabilir; yerel depo işlemleri için yetkili çevrimiçi GDP Desktop veya GDP Node ve yerel politika izni gerekir.

### Antigravity kapsamlı işlere başlamadan önce neden inspect_task_context çağırmalıdır?

inspect_task_context oturumu aktif depo, Task, Lane, kapsam talepleri, Agora tartışmaları ve son kontroller hakkında bilgilendirir; böylece Antigravity başka bir ekip arkadaşıyla veya paralel ajanla çakışmaz.

### Antigravity, GDP kullanarak başka bir bilgisayara iş yönlendirebilir mi?

Evet. list_gdp_nodes, select_gdp_node ve get_selected_gdp_node araçlarıyla başka bir yetkili GDP Desktop cihazını dinamik olarak hedefleyebilir ve o uzak düğüm için GDP’nin aracılı yama/kontrol araçlarını kullanır.

### GDP, Antigravity çalışma alanımdaki ilgisiz yerel değişiklikleri nasıl korur?

GDP’nin çalışma alanı koordinasyonu ve kronik kayıtları aktif kapsamları izler; Antigravity’nin ilgisiz düzenlemeleri korumasını ve yalnızca hedeflenen kesin yolları yayımlamasını sağlar.

### Uzun bir Antigravity oturumunu ChatGPT, Codex veya Claude’a nasıl devrederim?

Oturumu bitirmeden veya sıkıştırma öncesinde checkpoint_context çağırın. Aynı GDP hesabına ve çalışma alanına yetkili başka herhangi bir yapay zeka resume_context ile doğrulanmış kanıt referanslarıyla devam edebilir.

### ChatGPT veya Claude gibi başka bir yapay zeka yerel Antigravity oturumu başlatabilir mi?

Evet. external_agent kullanılabilir ve Antigravity yerelde kurulu ve uygunsa, GDP Desktop yerel politika modunuz altında sınırlı Antigravity oturumları oluşturabilir, izleyebilir ve mesaj gönderebilir.

### GDP, Antigravity’nin doğrulama olmadan otomatik Git push atmasına izin verir mi?

Hayır. GDP’nin İddia ≠ Kanıt sözleşmesinde request_git_publication yalnızca gerçek doğrulama kanıtları oluştuktan sonra kesin yollar için yapılan ayrı bir adımdır; yerel Git yetkisi GDP Desktop’ta kalır.

### Bir Antigravity oturumu kota veya bağlam sınırına ulaşırsa ne olur?

GDP checkpoint’leri ve dayanıklı işlem kayıtları sayesinde durum kaybolmaz. Bekleyen işlemleri inspect_operation veya await_gdp_cycle ile uzlaştırıp yeni bir oturumda ya da başka bir sağlayıcıda temizce devam edebilirsiniz.

### GDP hem Antigravity IDE hem de Antigravity CLI ile çalışır mı?

Evet. İkisi de aynı yönetilen https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır ve aynı Task, Lane, Agora ve GDP Desktop kontrol düzlemini paylaşır.
