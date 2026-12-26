# Google ile GDP — Gemini ve Antigravity için Yerel Kontrol

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/google  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/google](../../en/integrations/gdp-with-google.md)  
> **MCP `doc_id`:** `gdp-with-google` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

Gemini’nin geniş bağlam analizini ve Antigravity’nin ajan destekli IDE/CLI oturumlarını GDP Desktop yerel yetkisi, Patch Doctor ve sağlayıcılar arası devirle birleştirin.

---

Gemini iş akışlarını ve Antigravity IDE/CLI oturumlarını yerel depolarınıza bağlayın; doğrulanmış kanıt, çoklu düğüm yönlendirmesi ve OpenAI/Anthropic’e açık devirle çalışın.

Gemini MCP / CLI ve Antigravity IDE / CLI Köprüsü

## Bağlantı Modları

- Antigravity Doğal MCP
- Gemini MCP / CLI Akışları
- Çoklu Ajan Sürekliliği

## Neden GDP ile Kullanılır?

### Gemini ile Depo Ölçeğinde Analiz

GDP’den gelen doğrulanmış dosya paketlerini, farkları ve kontrol çıktılarını manuel kopyala-yapıştır kayması olmadan Gemini’a aktarın.

### Denetimli Antigravity Oturumları

Antigravity oturumlarını GDP görev bağlamı, Patch Doctor güvenliği ve seçici Git yayınıyla koordine edin.

### Her Ekosisteme Açık Köprü

Derin incelemeyi Gemini veya Antigravity’de başlatın; doğrulanmış checkpoint’i doğrudan Codex, ChatGPT veya Claude’a devredin.

## Gemini ↔ Antigravity Köprüsü

Geniş kod tabanındaki çok dosyalı etkileşimleri Gemini ile izleyin, planı GDP checkpoint’inde sabitleyin ve uygulamayı Antigravity’de yerel doğrulamayla tamamlayın.

- **Gemini:** Geniş bağlam sentezi ve teşhis (`gdp-with-gemini`)
- **GDP Desktop ve Süreklilik:** `suggest_file_pack`, `checkpoint_context`, `external_agent`
- **Antigravity:** IDE/CLI uygulama ve doğrulama (`gdp-with-antigravity`)

> GDP, Me the Tech tarafından geliştirilen bağımsız bir üründür; Google ile bağlantılı değildir ve Google tarafından desteklenmez. Google, Gemini ve Antigravity ilgili sahiplerinin ticari markalarıdır.

## Sıkça Sorulan Sorular

Gemini, Gemini CLI ve Antigravity’yi GDP Desktop ile eşleştirme, çoklu düğüm yönlendirmesi, süreklilik checkpoint’leri ve sağlayıcılar arası devir hakkında sık sorulan sorular.

### Gemini ve Antigravity bir GDP iş akışında birbirini nasıl tamamlar?

Gemini geniş bağlamlı depo analizi, çok dosyalı bağımlılık takibi ve günlük sentezinde öne çıkar; Antigravity ise çok adımlı araç kullanımıyla IDE ve CLI uygulamasında güçlüdür. GDP ikisini yapısal dosya paketleri, ortak checkpoint’ler ve yerel doğrulamayla birleştirir.

### Antigravity IDE veya CLI’ı GDP’ye nasıl bağlarım?

Antigravity’de barındırılan GDP MCP uç noktasını (https://mcp.methe.tech/gdp/mcp) ekleyin veya GDP eklentisini kurun, tarayıcı OAuth yetkilendirmesini tamamlayın ve onaylı depolarınızla GDP Desktop’ı açık tutun.

### GDP, Antigravity’nin doğal dosya ve terminal araçlarının yerini mi alır?

Hayır. Doğrulanmış yerel çalışma alanında Antigravity hızlı doğal editör ve terminal araçlarını kullanmaya devam eder; GDP ise süreklilik checkpoint’leri, Agora çalışma alanı koordinasyonu, kanıt doğrulaması, çoklu düğüm yönlendirmesi ve kontrollü Git yayını için ortak kontrol düzlemi olur.

### GDP, external_agent üzerinden yerel Antigravity veya Gemini CLI oturumlarını koordine edebilir mi?

Evet. GDP Desktop kurulu ve uygun durumdaki Antigravity ve Gemini CLI çalışma zamanlarını yerel izin modunuz, kesin oturum kimlikleri, olay imleçleri ve Acil Durdurma sınırlarıyla yönetebilir.

### GDP, Gemini’nin büyük kod depolarını temizce okumasını nasıl sağlar?

suggest_file_pack, search_repo ve read_files gibi araçlar, eski manuel yüklemeler yerine onaylı makinenizden güncel ve hedefli depo dilimlerini doğrudan toplar.

### Antigravity’de başlattığım bir projeden bir parçayı Codex veya Claude Code’a devredebilir miyim?

Evet. Doğrulanmış ilerlemeyi ve kesin dosya kapsamını checkpoint_context ile kaydedip çalışma alanı kapsamlarını kontrol ederek Codex veya Claude Code’un aynı GDP şeridinden temizce devam etmesini sağlayabilirsiniz.

### Antigravity, GDP üzerinden başka bir Windows bilgisayarı yönetebilir mi?

Evet. Çoklu düğüm yönlendirmesiyle (list_gdp_nodes, select_gdp_node, get_selected_gdp_node) özel IP tanımlamadan veya SSH portu açmadan hesabınıza bağlı başka bir yetkili Windows GDP Desktop cihazını hedefleyebilirsiniz.

### GDP, Google AI veya Gemini kotalarımı yeniden satar mı?

Hayır. Google, Gemini ve Antigravity planlarınız sıfır token komisyonuyla GDP’den tamamen ayrı kalır.

### Paralel Antigravity ajanları çalışırken commitlenmemiş değişiklikler nasıl korunur?

GDP’nin çalışma alanı koordinasyonu, Agora kroniği ve Patch Doctor ön-görüntü kontrolleri aktif kapsamları görünür kılar ve paralel yerel emeğin sessizce ezilmesini engeller.

### Antigravity’yi macOS veya Linux’ta çalıştırıyorsam GDP’yi kullanabilir miyim?

GDP Desktop yerel politika yürütmesi şu anda Windows üzerindedir. Ancak macOS veya Linux’taki Antigravity ya da Gemini istemcisi https://mcp.methe.tech/gdp/mcp üzerinden hesabınıza bağlı çevrimiçi bir Windows GDP Desktop düğümüne uzaktan bağlanabilir.
