# GDP ile Anthropic — Claude ve Claude Code Kontrol Düzlemi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/anthropic  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/anthropic](../../en/integrations/gdp-with-anthropic.md)  
> **MCP `doc_id`:** `gdp-with-anthropic` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-30

Claude’un derin akıl yürütmesini ve Claude Code’un terminal iş akışlarını GDP Desktop yerel politikaları, Patch Doctor doğrulaması ve sağlayıcılar arası süreklilikle birleştirin.

---

Claude’un mimari derinliğini Claude Code’un terminal hızıyla birleştirin; yerel kanıt, açık onay sınırları ve sağlayıcılar arası taşınabilirlikle kontrolü koruyun.

Uzak Claude MCP Bağlayıcısı ve Yerel Claude Code Çalışma Zamanı

## Bağlantı Modları

- Claude Özel MCP Bağlayıcısı
- Claude Desktop ve Web
- Yerel Claude Code Köprüsü

## Bir değişikliği Claude ile doğrulayın

### Değişiklikleri Claude’da inceleyin

Depo farkını ve mevcut GDP test sonuçlarını inceleyip hangi noktaların hâlâ kontrol gerektirdiğini belirleyin.

### Kontrolü Claude Code’da çalıştırın

Tam dosya yolunu ve kontrolü Claude Code’a aktarın. Testi onaylı depoda, yerel izinler kapsamında çalıştırın.

### Sonucu göreve kaydedin

Test sonucunu ve açık kalan soruları GDP görevine ekleyin. Sonraki inceleme aynı kapsamdan devam edebilir.

## Claude ↔ Claude Code Köprüsü

Mimari kararları ve değişmezleri Claude’da belirleyip GDP’ye checkpoint olarak kaydedin; sınırlı düzenlemeleri Claude Code ile yürütürken tüm değişen dosyaları ve test kanıtlarını GDP Desktop’ta izleyin.

- **Claude:** Tasarım, denetim ve diff inceleme (`gdp-with-claude`)
- **GDP Desktop ve Süreklilik:** `inspect_continuity`, `external_agent`, `verify_operation`
- **Claude Code:** Terminal düzenlemeleri ve testler (`gdp-with-claude-code`)

## Ürün ve Araç Sayfaları

- **Claude** (`gdp-with-claude`): Claude web, Cowork veya Claude Desktop’ı uzak MCP ile bağlayıp yerel kodu inceleyin, yamaları gözden geçirin ve kanıtları doğrulayın. — https://mcp.methe.tech/gdp/ile/anthropic/claude
- **Claude Code** (`gdp-with-claude-code`): Terminaldeki Claude Code oturumlarını GDP sürekliliği, çalışma alanı koruması, kanıt kayıtları ve yerel external_agent kontrolüne bağlayın. — https://mcp.methe.tech/gdp/ile/anthropic/claude-code

> GDP, Me the Tech tarafından geliştirilen bağımsız bir üründür; Anthropic ile bağlantılı değildir ve Anthropic tarafından desteklenmez. Anthropic, Claude ve Claude Code ilgili sahiplerinin ticari markalarıdır.

## Sıkça Sorulan Sorular

Claude ve Claude Code’u GDP’ye bağlama, uzak MCP bağlayıcı izinleri, yerel external_agent koordinasyonu ve sağlayıcılar arası devir hakkında sık sorulan sorular.

### Claude ve Claude Code, GDP üzerinden birlikte nasıl çalışır?

Claude web veya Claude Desktop üzerinden mimari tasarım, teknik kapsam ve bağımsız kod incelemesi yürütür; Claude Code ise terminalde hızlı düzenleme ve test döngülerini çalıştırır. GDP ikisini doğrulanabilir kayıtlarla tek Task ve Lane altında birleştirir.

### Hangi Claude planları GDP uzak MCP bağlayıcısını destekler?

Uzak MCP özel bağlayıcıları Free, Pro, Max, Ultra, Team ve Enterprise planlarında Claude, Cowork ve Claude Desktop üzerinde kullanılabilir. Free hesapları bir özel bağlayıcıyla sınırlıdır; Team ve Enterprise kuruluşlarında ekleme yetkisi yöneticilerdedir.

### Claude bulutta çalışıyorken Windows bilgisayarımdaki depoya nasıl ulaşır?

Claude, HTTPS üzerinden https://mcp.methe.tech/gdp/mcp adresindeki yönetilen GDP geçidine bağlanır. Windows bilgisayardaki GDP Desktop ise geçide giden kimlik doğrulamalı bir bağlantı kurar; bilgisayarınızda dışa açık port açmanız gerekmez.

### Claude Code zaten yerelde dosya düzenliyorsa neden GDP ile birlikte kullanmalıyım?

GDP; sağlayıcılar arası süreklilik (ChatGPT, Codex, Gemini veya Antigravity’ye devir), çoklu ajan çakışma koruması, Patch Doctor geri alma geçmişi, GDP Web üzerinden uzaktan izleme ve ayrı Git yayın kapıları ekler.

### ChatGPT veya Claude web üzerinden yerel bir Claude Code oturumu başlatıp izleyebilir miyim?

Evet; hesaba bağlı bağlantınız external_agent aracını sunuyorsa ve yetkili Windows cihazınızda Claude Code kurulu ve uygunsa başlatıp izleyebilirsiniz. Her iletimde kesin session_id, çalışma zamanı nesli ve idempotency koruması uygulanır.

### Uzun bir Claude veya Claude Code oturumu bağlam sıkıştırmasına ya da limite takılırsa ne olur?

Sohbet veya sağlayıcı değiştirmeden önce checkpoint_context ile sınırlı bir GDP checkpoint’i kaydedin. Yeni bir Claude oturumu — ya da Codex, Gemini veya Antigravity — hedefleri, değişmezleri ve kanıt referanslarını doğrudan devralabilir.

### Claude Desktop ve Claude Code aynı onaylı depoda güvenle çalışabilir mi?

Evet. GDP Desktop depo sınırlarını korur ve çalışma alanı koordinasyon durumunu paylaşır; böylece paralel veya ardışık oturumlar aktif kapsamları ve commitlenmemiş farkları görür.

### GDP, Anthropic token kullanımım için ek komisyon alır mı?

Hayır. Claude aboneliğiniz veya Anthropic kullanımınız tamamen sizinle Anthropic arasında kalır; Me the Tech hiçbir model token komisyonu almaz.

### Kuruluşlar GDP’yi tüm Claude Team veya Enterprise üyeleri için tek seferde yayımlayabilir mi?

Evet. Organization Owners, Primary Owners veya yetkili Library yöneticileri Organization settings → Connectors → Add → Custom → Web üzerinden https://mcp.methe.tech/gdp/mcp adresini ekleyebilir; üyeler kendi Me the Tech OAuth yetkilendirmesiyle bağlanır.

### Claude bağlayıcısını yetkilendirmek Claude’a otomatik yazma izni verir mi?

Hayır. Bağlayıcı yetkilendirmesi yalnızca kimliği doğrulanmış MCP erişimi kurar. Her depo için GDP Desktop Inspect’te açık onay gerekir ve seçili yerel politika modunuz geçerliliğini korur.
