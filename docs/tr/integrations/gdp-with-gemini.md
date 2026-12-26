# Gemini ile GDP — MCP ve Gemini CLI Yerel Kontrolü

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google/gemini  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google/gemini](../../en/integrations/gdp-with-gemini.md)  
> **MCP `doc_id`:** `gdp-with-gemini` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Gemini CLI ve MCP destekli Gemini iş akışlarını GDP Desktop politikaları, yapısal dosya paketleri ve sağlayıcılar arası süreklilikle yerel depolarınıza bağlayın.

---

**Yönetilen MCP · Gemini CLI** — Gemini’nin geniş bağlam penceresini gerçek depo zekasına dönüştürün; kesin yerel dosyaları okuyun, iddiaları doğrulayın ve her kodlama ajanına temiz devir yapın.

## Teknik Bağlantı Özeti

- **Yön:** Çift Yönlü · Gelen MCP + Yerel Gemini CLI
- **Kanal:** `https://mcp.methe.tech/gdp/mcp`
- **Kimlik Doğrulama:** OAuth 2.1 (MCP) + Yerel Politika Modu (Gemini CLI)
- **Yerel Yetki:** GDP Desktop Inspect ve Patch Doctor doğrulaması
- **Anahtar GDP Araçları:** `suggest_file_pack`, `read_files`, `search_repo`, `verify_claim`, `checkpoint_context`

## Nasıl Çalışır?

### 1. Yapısal Dosya Paketleri

Kopyala-yapıştır karmaşası olmadan suggest_file_pack ve read_files ile güncel depo dilimlerini Gemini’a aktarın.

### 2. Çapraz Depo Kök Neden Analizi

Koda dokunmadan önce birden çok depodaki çalışma alanlarını ve farkları inceleyip kök nedeni netleştirin.

### 3. Kanıta Dayalı Doğrulama

Geniş bağlamlı planların gerçek dosya durumuna dayanması için önerileri doctor_patch ve verify_claim ile sınayın.

### 4. Antigravity veya Codex’e Devir

Gemini’nin analizini GDP’de checkpoint olarak kaydedip doğrulanmış özeti doğrudan Antigravity, Codex veya Claude Code’a devredin.

## Adım Adım Kurulum

### 1. Deponuzu GDP Desktop’ta onaylayın

Windows’ta GDP Desktop’ı açın, hedef Git deponuzu Inspect’e ekleyin ve çevrimiçi olduğunu doğrulayın.

### 2. Gemini CLI veya MCP istemcisini GDP’ye bağlayın

Gemini CLI / MCP yapılandırmanıza https://mcp.methe.tech/gdp/mcp adresini tanımlayın ve tarayıcı OAuth yetkilendirmesini tamamlayın.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. Salt okunur depo özetiyle başlayın

Kesin cihazı, dalı ve çalışma ağacı durumunu doğrulamak için önce list_gdp_nodes ve repo_summary çağırın.

## Örnek Başlangıç İstemleri

- **Doğrulanmış okuma paketi oluştur:** "Aktif GDP çalışma alanımı seç, kimlik doğrulama akışı için önerilen dosya paketini oluştur ve düzenleme yapmadan tüm çağrı yollarını çıkar."
- **Antigravity için checkpoint kaydet:** "Kök nedeni, etkilenen dosya yollarını ve doğrulama ölçütlerini içeren bir GDP checkpoint’i kaydet; Antigravity düzeltmeyi uygulasın."

## Araçlar Arası Devir (Handoff) Senaryoları

### Gemini → Antigravity (Analizden Teslimata)
- **Akış:** Gemini kod tabanını haritalar → checkpoint_context → Antigravity uygular ve test eder
- Gemini’nin geniş bağlam sentezini aynı GDP şeridinde doğrudan uygulanabilir bir Antigravity oturumuna dönüştürün.

### Gemini → ChatGPT (Sağlayıcılar Arası Takip)
- **Akış:** Gemini kök nedeni bulur → GDP Süreklilik → ChatGPT uzaktan inceler
- Gemini ile başlattığınız araştırmayı kayıtlı GDP checkpoint’i üzerinden ChatGPT web veya mobilde takip edin.

## Yerel Güvenlik ve Yetki Sınırları

- Google / Gemini hesabınız ve kotalarınız GDP’den tamamen ayrı kalır.
- external_agent üzerinden yönetilen Gemini CLI oturumları yerel depo ve komut politikalarına uyar.
- Her dosya değişikliği ve Git yayını GDP Desktop’ta yerel kapıdan geçer.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Google ile bağlantılı değildir.

## Sıkça Sorulan Sorular

Gemini ve Gemini CLI’ı GDP’ye bağlama, yapısal dosya paketleri, çoklu düğüm yönlendirmesi, yerel yetki ve Antigravity/Codex devirleri hakkında sorular.

### Gemini, GDP üzerinden yerel kod depolarına nasıl bağlanır?

MCP destekli Gemini iş akışları ve Gemini CLI, OAuth 2.1 ile ortak https://mcp.methe.tech/gdp/mcp uç noktasına bağlanır; Windows makinenizdeki GDP Desktop ise depo onayını ve yerel yürütme politikasını uygular.

### Çok sağlayıcılı bir GDP akışında Gemini’nin en güçlü olduğu alan nedir?

Gemini; suggest_file_pack ve read_files ile kod tabanının geniş bölümlerini analiz etme, çok dosyalı bağımlılıkları izleme ve günlükleri tarama konusunda öne çıkar; ardından bir uygulama ajanı için temiz bir GDP checkpoint’i bırakır.

### GDP Desktop yerel Gemini CLI oturumlarını external_agent ile koordine edebilir mi?

Evet. GDP Desktop’ın external_agent çalışma zamanı, açık depo ve onay politikanız altında kurulu ve uygun yerel Gemini CLI oturumlarını keşfedip koordine edebilir.

### Gemini’de çıkardığım kök neden analizini doğrudan Antigravity’ye nasıl devrederim?

Gemini’den doğrulanmış kök nedeni, dosya yollarını ve kabul kontrollerini checkpoint_context ile kaydetmesini isteyin. Aynı depoda Antigravity’yi açıp resume_context çağırdığınızda uygulamaya anında başlanabilir.

### Gemini birden fazla Windows bilgisayardaki depoları inceleyebilir mi?

Evet. Çoklu bilgisayar destekleyen GDP planlarında Gemini, dosya okumadan önce list_gdp_nodes ile çevrimiçi cihazları listeleyip select_gdp_node ile kesin hedef cihazı seçebilir.

### MCP yetkilendirmesi verdiğimde Gemini otomatik yazma izni alır mı?

Hayır. Her deponun GDP Desktop Inspect’te açıkça açılıp onaylanması gerekir; yazma ve kontrol işlemleri seçtiğiniz yerel politika moduna tabidir.

### GDP, Gemini planlarındaki uydurma dosya yollarını nasıl engeller?

Gemini canlı depo ağacını, aramaları ve güncel farkları doğrudan GDP araçlarından (list_files, search_repo, git_diff) okur; önerilen yamalar diske dokunmadan önce doctor_patch ile doğrulanır.

### Aynı görevde Gemini’yi Codex veya Claude ile birlikte kullanabilir miyim?

Evet. Araştırmayı Gemini’da başlatın, uygulamayı Codex veya Claude Code’da yapın, denetimi Claude’da tamamlayın — GDP hepsi boyunca tek bir Task ve Lane sürekliliği korur.

### Gemini API veya Google abonelik token’larım için Me the Tech’e ödeme yapar mıyım?

Hayır. Google ve Gemini abonelikleriniz sıfır komisyonla tamamen sizde kalır.

### Gemini’nin önerdiği her değişikliği uygulamadan önce incelemek istersem ne yapmalıyım?

GDP Desktop’ı Approval modunda tutun. submit_patch ile gelen her yama satır satır inceleme ve tek tıkla geri alma güvencesiyle Inspect’te bekler.
