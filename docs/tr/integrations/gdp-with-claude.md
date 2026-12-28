# GDP ile Claude — Uzak MCP Bağlayıcısı ve Yerel Onay

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/anthropic/claude  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/anthropic/claude](../../en/integrations/gdp-with-claude.md)  
> **MCP `doc_id`:** `gdp-with-claude` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Claude ve Claude Desktop’ı GDP’nin yönetilen OAuth MCP uç noktasıyla yerel Git depolarınıza bağlayın; yürütme politikasını ve kanıtı GDP Desktop’ta yerel tutun.

---

**Yönetilen MCP Bağlayıcısı** — Claude’un titiz akıl yürütmesini HTTPS MCP üzerinden yerel depolarınıza taşıyın; açık yerel onay, Patch Doctor güvenliği ve sağlayıcılar arası süreklilikle çalışın.

## Teknik Bağlantı Özeti

- **Yön:** Gelen · Uzak Özel MCP Bağlayıcısı
- **Kanal:** `https://mcp.methe.tech/gdp/mcp`
- **Kimlik Doğrulama:** OAuth 2.1 tarayıcı yetkilendirmesi (Free, Pro, Max, Team, Enterprise)
- **Yerel Yetki:** GDP Desktop Inspect (onay, aktif veya özel politika)
- **Anahtar GDP Araçları:** `read_files`, `search_repo`, `doctor_patch`, `verify_claim`, `checkpoint_context`

## Nasıl Çalışır?

### 1. Gerçek Koda Dayalı Mimari

Claude’un eski kod parçaları yerine doğrudan canlı depo dosyalarını okuyarak tasarım yapmasını sağlayın.

### 2. Bağımsız Diff Denetimi

Codex, Antigravity veya Claude Code tarafından üretilen yamaları ve testleri gerçek kanıtlara karşı denetleyin.

### 3. Cerrahi Yama Önerileri

Otomatik hunk teşhisi ve geri alma geçmişiyle temiz unified diff önerilerini GDP Desktop Inspect kuyruğuna gönderin.

### 4. Uzun Görev Checkpoint’leri

Uzun mimari tartışmaları herhangi bir terminal ajanının temizce uygulayabileceği sınırlı GDP checkpoint’lerine dönüştürün.

## Adım Adım Kurulum

### 1. GDP Desktop’ı başlatın ve deponuzu açın

Depoyu barındıran Windows bilgisayarda GDP Desktop’ı açın ve hedef klasörü Inspect’te onaylayın.

### 2. Claude’da özel MCP bağlayıcısını ekleyin

Customize → Connectors → + Add → Add custom connector yolunu açın (Team/Enterprise için Organization settings), Git Diff Patcher adı ile https://mcp.methe.tech/gdp/mcp adresini girip OAuth’u tamamlayın.

```text
https://mcp.methe.tech/gdp/mcp
```

### 3. Sohbette etkinleştirin ve düğümü doğrulayın

Claude sohbetinde + → Connectors üzerinden Git Diff Patcher’ı etkinleştirin, cihazları listeleyin ve doğru depo çalışma alanını seçin.

## Örnek Başlangıç İstemleri

- **Çalışma ağacını incele ve denetle:** "Aktif GDP cihazımı ve çalışma alanımı seç; güncel git diff ile son kontrol çıktılarını incele ve dosya yazmadan olası regresyonları raporla."
- **Tasarım checkpoint’i kaydet:** "Mimari kararlarımızı, korunacak değişmezleri ve Claude Code ya da Antigravity için kesin dosya listesini içeren bir GDP checkpoint’i kaydet."

## Araçlar Arası Devir (Handoff) Senaryoları

### Claude → Claude Code (Tasarımdan Terminale)
- **Akış:** Claude tasarımı yazar → checkpoint_context → Claude Code uygular ve test eder
- Claude web/masaüstündeki üst düzey tasarımdan Claude Code’daki hızlı terminal uygulamasına kayıpsız geçin.

### Claude → Codex (Sağlayıcılar Arası Uygulama)
- **Akış:** Claude denetler ve sınırlar → GDP Şeridi → Codex dal üzerinde geliştirir
- Kritik tasarım incelemeleri için Claude’u kullanın; aynı GDP görevindeki sınırlı yama döngüsünü Codex’e devredin.

## Yerel Güvenlik ve Yetki Sınırları

- Anthropic yalnızca yönetilen HTTPS geçidine bağlanır; yerel portlarınız kapalı kalır.
- Team ve Enterprise planlarında kuruluş bağlayıcısı yayını yöneticiler tarafından kontrol edilir.
- Bağlayıcı yetkilendirmesi tek başına yama veya Git push çalıştırmaz.

> Me the Tech tarafından geliştirilen bağımsız entegrasyon. Anthropic ile bağlantılı değildir.

## Sıkça Sorulan Sorular

Claude ve Claude Desktop’ı uzak MCP ile GDP’ye bağlama, kurumsal bağlayıcılar, yerel onay sınırları ve sağlayıcılar arası devir hakkında sorular.

### GDP’yi Claude web veya Claude Desktop’a nasıl eklerim?

Customize → Connectors → + Add → Add custom connector yolunu açın; ad olarak Git Diff Patcher, uç nokta olarak https://mcp.methe.tech/gdp/mcp girin ve Me the Tech hesabınızla tarayıcı OAuth adımını tamamlayın.

### Claude Free planıyla GDP uzak MCP bağlayıcısını kullanabilir miyim?

Evet. Anthropic uzak özel MCP bağlayıcılarını Free, Pro, Max, Ultra, Team ve Enterprise planlarında destekler; Free hesapları bir özel bağlayıcıyla sınırlıdır.

### Bağlantıyı kurduğum halde Claude sohbetinde GDP araçları neden görünmüyor?

İlgili sohbetin içinde + menüsü → Connectors bölümünden Git Diff Patcher’ı etkinleştirin. Araçlar yine eksikse araç keşfini yenileyin ve GDP Desktop’ın çevrimiçi olduğunu doğrulayın.

### Claude benim incelemem olmadan doğrudan dosya değiştirebilir mi?

Yalnızca GDP Desktop’ta buna izin veren bir yerel politika modunu açıkça seçerseniz. Approval modunda Claude’un önerdiği her yama ve kontrol Inspect’te manuel onayınızı bekler.

### Team ve Enterprise yöneticileri GDP’yi tüm ekip için nasıl tanımlar?

Owners, Primary Owners veya Manage access to Libraries yetkili yöneticiler Organization settings → Connectors → Add → Custom → Web bölümünden https://mcp.methe.tech/gdp/mcp adresini ekler; her üye kendi Me the Tech hesabı ve yerel Desktop düğümüyle bağlanır.

### Claude, Codex veya Antigravity’nin ürettiği yamaları denetleyebilir mi?

Evet. GDP’nin en güçlü akışlarından biri budur: bir uygulama ajanı yerelde geliştirme ve test yaparken Claude aynı GDP şeridindeki gerçek farkı, kanıt fişlerini ve kontrol çıktılarını bağımsızca denetler.

### Claude’daki bir tasarım sohbetini Claude Code’a nasıl devrederim?

Claude’dan değişmezleri, dosya yollarını ve sonraki adımları içeren bir checkpoint’i checkpoint_context ile kaydetmesini isteyin; ardından Claude Code’da resume_context çağırın.

### Claude’un Windows bilgisayarıma yerel ağ erişimine ihtiyacı var mı?

Hayır. Claude yalnızca HTTPS üzerinden https://mcp.methe.tech/gdp/mcp adresine bağlanır; GDP Desktop ise onaylı işleri kendi şifreli giden bağlantısıyla alır.

### Claude bir kontrolü beklerken bilgisayarım uyku moduna geçerse ne olur?

GDP asla sahte tamamlandı bilgisi üretmez. İşlem açıkça beklemede veya düğüm erişilemez olarak görünür; bilgisayarınız yeniden çevrimiçi olduğunda yineleme kararı vermeden önce kesin işlem kaydını inceleyebilirsiniz.

### Tek Claude bağlayıcısıyla birden fazla Windows bilgisayara erişebilir miyim?

Evet. Çoklu bilgisayar destekleyen GDP planlarında her GDP Desktop cihazını Me the Tech hesabınıza bağlayıp Claude içinden list_gdp_nodes ve select_gdp_node ile tam hedef cihazı seçebilirsiniz.
