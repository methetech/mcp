# GDP Sürüm Notları ve Değişiklik Geçmişi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/surum-notlari  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/releases](../../en/reference/gdp-releases.md)  
> **MCP `doc_id`:** `gdp-releases` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-31

GDP v1.0.14.0 dahil tüm yayınlanmış 14 sürümün yeni özellik, iyileştirme, hata düzeltme ve güvenlik notları.

---

Git Diff Patcher (GDP) resmi sürüm geçmişi (14 yayınlanmış sürüm). Güncel sürüm: **v1.0.14.0**.

## v1.0.14 (Build 1.0.14.0 · 2026-12-31 · 21.5 MB)

*Windows için GDP Core — 1.0.14.0 (macOS ve Linux 1.0.14.0 eşzamanlı sürümü)*

### Yeni

- Kalıcı Uyuyan WebSocket Uyanma Kanalı: Hesap modundaki arka plan döngüsü artık 45 sn kenar ping, 55 dk temiz rotasyon, anlık iş bildirimi ve WebSocket kapalıysa otomatik 80 sn HTTPS uzun yoklamaya geçiş özellikli saf stdlib TLS WebSocket kanalı kullanır; Windows, macOS ve Linux genelinde boşta ağ ve bulut yükünü ciddi biçimde azaltır.
- 80 sn Boşta Uzun Yoklama Penceresi: Hesap ve ağ geçidi boşta yoklama penceresi 80 saniyeye çıkarılırken <10 ms yerel durdurma/iptal tepkiselliği ve kiralama güvenlik payı korundu.
- Cloudflare Pages GitHub Kaynağı ve Derleme Tanıları: preview_pages_create_project artık GitHub depo kaynağı ve derleme ayarlarını destekler; pages_delete_domain ile güvenli alan adı kaldırma ve başarısız Pages derleme günlüklerinde daha kapsamlı tanılama eklendi.

### Düzeltildi

- Çapraz Platform Çalışma Zamanı Sınır Eşitliği: gdp_node CLI ve GCP konsol işlemlerindeki yalnızca Windows içe aktarmaları temizlenerek Windows, macOS arm64 ve Linux x86_64 arasında birebir çalışma zamanı sınır eşitliği sağlandı.

### Güvenlik

- Fail-closed işletim sistemi çekirdek yalıtımı (Windows PSEC, macOS Seatbelt, Linux bubblewrap), DPAPI/Keychain/Secret Service sır koruması, WebSocket ve günlüklerde sıfır sır sızıntısı ve sıfır geliştirici sızıntılı paketleme korundu.

## v1.0.13 (Build 1.0.13.0 · 2026-12-29 · 21.3 MB)

*Windows için GDP Core — 1.0.13.0 (macOS ve Linux 1.0.13.0 eşzamanlı sürümü)*

### Yeni

- Güvenli Bulut Otopilotu ve Birleşik Ayarlar: Cloudflare Güvenli Üretim Otopilotu, süreli yetki pencereleri (timed lease), varsayılan 24 saatlik (7 güne kadar) önizleme geçerlilik süresi (preview_ttl_seconds) ve devre kesici sınırları artık GDPShell Ayarlar, GDP Web ve gdp cloud autopilot CLI üzerinden yapılandırılabilir.
- Kalıcı Cloudflare API Token ve Toplu Onay Ekranı: gdp cloud token-connect ile yerel DPAPI mühürlü kapsamlı Cloudflare token kaydı, 30 dakikalık OAuth oturumu ve bekleyen Cloudflare ile Google Cloud önizlemelerini tek yerel 127.0.0.1 inceleme ekranında bir arada onaylama desteği.
- Koşullu Atomik D1 SQL Değişiklikleri: Veritabanı saati korumaları, çoklu tablo EXISTS kontrolleri, uygulama anı önkoşul/sonkoşul doğrulaması ve otomatik Time Travel yer imleriyle parametreli tek ifadeli D1 INSERT/UPDATE/DELETE işlemleri.
- Google Cloud Console ve Cihaz Üstü Sır Eşitleme: Çoklu GCP projesi keşfi ve kaydı, Faturalandırma, etkin API servisleri, ETag korumalı IAM bağları, Cloud Run, Secret Manager üst verisi (yalnızca adlar), OAuth markaları, Apps Script incelemesi ve gizli değerleri MCP’ye taşımadan cihaz üstü CSPRNG ile sağlayıcılar arası (GCP Secret Manager, Cloudflare Pages, Apps Script) sır rotasyonu.

### Düzeltildi

- Çekirdek PSEC İçinde Yerel workerd/Miniflare/esbuild Testleri: Kapsamlı sanal kökler ve kısa AppContainer geçici dizini sayesinde PSEC yalıtımı gevşetilmeden yerel workerd D1 test paketleri çalışır.
- Temiz Quit GDP ve Daha Küçük Paket: Kapanış öncesi outbox kuyruğu boşaltılarak takılmasız çıkış sağlandı ve kullanılmayan çalışma zamanı modülleri budanarak MSIX boyutu 21.31 MB düzeyine indirildi.

### Güvenlik

- Fail-closed Çekirdek PSEC yalıtımı, sıfır sır sızıntısı, DPAPI/Keychain/Secret Service koruması ve sıfır geliştirici sızıntılı paketleme korundu.

## v1.0.12 (Build 1.0.12.0 · 2026-12-29 · 21.1 MB)

*Windows için GDP Core — 1.0.12.0*

### Yeni

- ~%70 Daha Hızlı Başlangıç ve Düşük Boşta Yük: Kademeli yüklenen (lazy-loaded) yetenek yürütücüleri ve sıfır içe aktarmalı yetenek manifesti sayesinde soğuk başlangıç gecikmesi ~%70 düşürüldü; boşta kullanılmayan bulut modülleri belleğe yüklenmez.
- Daha Düşük Bulut ve Yerel IPC Maliyeti: Çalışma alanı yeniden bildirim aralığı (180 sn → 600 sn) ve uzun yoklama penceresi (35 sn → 40 sn) genişletildi; arka plan kabuk yoklaması ve boşta terminal yenilemeleri kısılarak Windows, macOS ve Linux’ta arka plan uyanmaları azaltıldı.
- Üç Platformda Sıfır Şişkinlikli Paketleme: Windows MSIX’ten kullanılmayan standart kütüphane eklentileri çıkarıldı, macOS/Linux paketlerinden yalnızca Windows modülleri temizlendi ve Linux SecretStorage + cryptography bağımlılığı saf jeepney + OpenSSL 3 ctypes ile değiştirildi.

### Düzeltildi

- Güvenilir Quit GDP ve Hızlı Dosya Okumaları: Yerel kapanış sırası sertleştirilerek Quit GDP takılmaları giderildi; sınırlı çoklu dosya okuma ve depo arama performansı hızlandırıldı.

### Güvenlik

- Fail-closed işletim sistemi çekirdek yalıtımı (Windows PSEC, macOS Seatbelt, Linux bubblewrap), MSIX paket kimliği ve DPAPI / macOS Keychain / FreeDesktop Secret Service (RFC 2409 DH + HKDF-SHA256 + OpenSSL 3 AES-128-CBC) sır koruması korundu.

## v1.0.11 (Build 1.0.11.0 · 2026-12-27 · 21.2 MB)

*Windows için GDP Core — 1.0.11.0*

### Yeni

- Birleşik Tek Çalışma Zamanı Paketi (~%70 Küçülme): GDP Core, denetim ve Node çalışma zamanları yerleşik OpenSSL 3 destekli tek paylaşımlı çalışma zamanında birleştirildi; kurulu disk alanı ~180 MB’tan ~55 MB’a, Store indirme boyutu ~68 MB’tan ~21 MB’a düştü ve süreçler arası ortak RAM sayfası paylaşımı sağlandı.
- Dış Ajan Çalışma Zamanı V2 (Codex ve Antigravity): Çoklu profil disk dizinleyici ve gerçek zaman damgasına göre sıralı salt okunur zaman çizelgesi gözlemcisi; mesaj göndermeden oturum başlıklarını, ileti sayılarını, düşünce özetlerini ve maskelenmiş araç/komut geçmişini sunar.

### Düzeltildi

- Windows 11 ve Chrome 159+ Yerel Sayfa Yakalama: Python 3.12+ geçici dizin ACL kısıtları ve Chrome başlatıcı zamanlama yarışları giderilerek yerel önizleme PNG yakalamaları güvenilir hale getirildi.
- Daha Açık Yerel Önizleme Tanıları: Ulaşılamayan önizleme portları ve 2xx dışı yanıtlar artık genel iç hata yerine açık önkoşul mesajı döndürür.

### Güvenlik

- Fail-closed çekirdek yalıtımı (Windows PSEC, macOS Seatbelt, Linux bubblewrap), MSIX paket kimliği, DPAPI/Keychain sır koruması ve sıfır geliştirici sızıntılı Store paketlemesi korundu.

## v1.0.10 (Build 1.0.10.0 · 2026-12-27 · 68.3 MB)

*Windows için GDP Core — 1.0.10.0*

### Yeni

- Birinci Sınıf Unity ve Blender Yerel Uygulama Köprüsü: İstenmeyen Unity yükseltmelerini önleyen kesin proje sürümü eşleştirme, Unity C# Domain Reload port kurtarma, çökme güvenli .cs/.meta temizliği ve Blender/Unity dışa aktarım kaynak manifestleri.
- Birleşik Cloudflare Platform v2: Artımlı OAuth kapsamları; üretim SHA-256 onayları ve tetikleyici duyarlı atomik D1 migrasyonlarıyla kontrollü D1, Pages, Workers, R2, KV, DNS, WAF, Önbellek ve Turnstile işlemleri.
- C# Yama Koruması: Yama uygulama sırasında çevrimdışı C# sözdizimi doğrulaması, bozulma/çakışma tespiti ve dosya bazlı SHA-256 kanıt kaydı.

### Düzeltildi

- Windows PSEC Sanal Kök: Kapsamlı geçici sürücü kökleri, üst dizin gezintisi açmadan çekirdek AppContainer içinde Wrangler/esbuild derlemelerine olanak tanır.
- GitHub Uzak Depo Kurulumu, D1 Atomik Migrasyonlar (PRAGMA temizliği ve sıfır tekrarlı alındı uzlaştırması) ve Masaüstü Tema Yalıtımı düzeltildi.

## v1.0.9 (Build 1.0.9.0 · 2026-12-25 · 67.3 MB)

*Windows için GDP Core — 1.0.9.0*

### Yeni

- Evrensel Yerel Uygulama Köprüsü (local.app_bridge.v1): GDP’nin barındırılan MCP araçlarının, uygulama bazlı Node güncellemesine gerek kalmadan Windows, macOS ve Linux’ta kurulu masaüstü ve motor uygulamalarını keşfetmesini, başlatmasını, bağlanmasını, incelemesini ve otomatikleştirmesini sağlayan sıfır bağımlılıklı yerel yürütme katmanı.
- Eklentisiz Yerel Blender Entegrasyonu (3.x–5.x): Üçüncü parti eklenti veya uvx gerektirmeden canlı GUI ya da arka plan oturumları açın, sahneyi inceleyin, geri alınabilir Python betikleri çalıştırın, çalışma alanı dosyalarını içe/dışa aktarın ve yerel viewport görseli alın.
- Uygulamalar Arası Genişletilebilirlik: Satır içi CLI argümanları, PathFence korumalı geçici çalışma alanı dosyaları, asenkron tek-örnek aktarım, yavaş açılan motorlar için hazır bekleme, zaten açık uygulamalara bağlanma, çoklu PNG/JPEG/WebP yakalama ve yerel HTTP, TCP ile WebSocket RPC desteği.
- Yerel Politika CLI’ı: Uygulama izinlerini gdp app-bridge list|grant|revoke ile yönetin; Hold My Beer açıkken onay kesintisi olmadan çalışır.

### Güvenlik

- Hold My Beer açıkken dahi aşılamayan güvenlik sınırları: Acil Duraklatma her zaman engeller, kabuklar/terminaller/yorumlayıcılar yasaklıdır, alt süreç ortamından sırlar temizlenir, dosya erişimi PathFence içinde kalır, yerel RPC yönlendirmesiz biçimde 127.0.0.1’e sabitlenir ve Windows Job Object yetim süreç bırakmaz.

## v1.0.8 (Build 1.0.8.0 · 2026-12-25 · 66.7 MB)

*Windows için GDP Core — 1.0.8.0*

### Yeni

- Yetkili WSL2 ve NOCA Broker’ı: İsteğe bağlı, depo kapsamlı, root olmayan WSL2 ön kontrol, NOCA CLI ve izin listeli depo betiği yürütmesi (gdp wsl-broker CLI ve Core IPC yönetimiyle).
- İlk GitHub Yayını ve Özel Uzak Depo Kurulumu: Yeni depolar için hassas dosya taraması ve host üzerinden özel GitHub deposu oluşturma ile ilk yayın sınırı 250 dosyaya çıkarıldı.
- Canlı Kontrol Akışı ve Önizleme Servisleri: Çalışan kontroller için canlı çıktı akışı, komut bazlı zaman aşımı, depo-içi kısıtlı çalışma dizini (cwd), kalıcı depo önbelleği ve onaylı portlarda yerel önizleme servisleri eklendi.

### İyileştirildi

- Çapraz Platform 1.0.8.0 Hizalaması: Açık platform/kanal bildirimiyle birleşik Windows, macOS ve Linux düğüm raporlaması, macOS/Linux depo kaldırma, yerel gdp:// yetkilendirme onayı ve Linux’ta kesintisiz yerinde servis yükseltmesi.
- Çalışma Alanı ve Git İncelemesi: fs.list.v1 artık boş dizin yollarını da sınırlı biçimde bildiriyor ve salt okunur git symbolic-ref mutasyonlara izin vermeden destekleniyor.

### Düzeltildi

- Windows PSEC sandbox içinde depo-içi PowerShell betiklerindeki UnauthorizedAccess yürütme politikası hatası giderildi.
- Yetkili WSL broker komutlarında CLI-Core state kökü yönlendirmesi ve dispatcher politika doğrulaması düzeltildi.

### Güvenlik

- Fail-closed işletim sistemi çekirdek yalıtımı (Windows PSEC, macOS Seatbelt, Linux bubblewrap), WSLENV="" sır izolasyonu, Job Object süreç gözetimi, fortress/acil duraklatma denetimi ve sıfır geliştirici sızıntılı Store paketlemesi korundu.

## v1.0.7 (Build 1.0.7.0 · 2026-12-23 · 66.0 MB)

*Windows için GDP Core — 1.0.7.0*

### Yeni

- Birleşik Ana Ekran ve Güncellemeler Merkezi: Genel Bakış, Bağlantılar ve Güncellemeler; doğrudan Giriş Yap veya hesapsız kurulum, canlı tanılama ve okundu/okunmadı gelen kutusuyla tek çalışma alanında birleştirildi.
- Web Terminal Onayı ve Tam Ayarlar: GDP Web üzerinden bekleyen kontrolleri onaylayın veya reddedin, Web terminal komutlarını yerel sandbox içinde çalıştırın ve tüm cihaz politikalarını uzaktan yapılandırın.
- Sıfırdan Paket Kurulumu (Greenfield Bootstrap): Hold My Beer modunda yeni depolarda önceden kilit dosyası (lockfile) olmadan npm, pnpm, yarn veya bun paketleri kurun.
- Salt Okunur Plan Yürütücü ve Ortak Çekirdek: macOS ve Linux ile paylaşılan birleşik 1.0.7.0 çekirdeği üzerinde daha hızlı yapay zeka analizi için sınırlı fs.plan.v1 yürütmesi eklendi.

### İyileştirildi

- Hızlı İnceleme ve Kademeli Farklar: Önbellekli anında sekme geçişleri ve uzun farkları kesmek yerine kademeli (lazy) yükleyen önizleme.
- Sadeleştirilmiş Masaüstü Arayüzü: GDP Web ile birebir eşleşen araç ipuçlu ikon anahtarlar, dinamik pencere başlıkları, daraltılabilir kompakt kenar çubuğu ve daha temiz klavye gezintisi.
- Daha Düşük Boşta Yük: Daha uzun boşta yoklama aralığı, uç nokta geri çekilmesi (backoff) ve daha dengeli outbox zamanlamasıyla arka plan trafiği ve CPU kullanımı azaltıldı.

### Düzeltildi

- Büyük depolarda commit edilmemiş dosyaların kaybolmasına veya hızlı sekme geçişlerinde önceki sekmeye geri atılmasına yol açan İnceleme hataları giderildi.
- Open GDP CLI başlatma, şerit açılır menüleri, çıkış durumu ikonları ve depo bazlı Hold My Beer geçersiz kılma sorunları düzeltildi.

### Güvenlik

- Fail-closed PSEC yalıtımı, DPAPI sır depolaması, Web çalıştırmalarında acil duraklatma ile engelleme listesi kontrolleri ve sıfır geliştirici sızıntılı paketleme korundu.

## v1.0.6 (Build 1.0.6.0 · 2026-12-17 · 66.4 MB)

*Windows için GDP Core — 1.0.6.0*

### Yeni

- Tüm Dosyaları İnceleme ve Temiz Kaynak Önizleme: İnceleme’de commit edilmemiş Git değişiklikleri ile tüm depo ağacı arasında geçiş yapın, commit’li kaynak dosyaları yerinde önizleyin ve varsayılan editörünüzde açın.
- Eşzamanlı Workbench Köprüsü ve Kontrol Durumu: Masaüstü, Web ve CLI’ı hizalı tutmak için CAS korumalı uzak workbench istekleri ve tek RPC’lik düğüm doğrulama durumu eklendi.
- Terminal Şerit Kontrolü ve CLI Eşitliği: Şerit bazlı ve toplu terminal iptali, korunan Git porcelain durum sütunları, read_patch incelemesi ve genişletilmiş gdp CLI desteği eklendi.

### İyileştirildi

- Birleşik Ayar Senkronizasyonu: Masaüstü/Web/CLI ayar sınıflandırması, çevrimdışı önbellek dayanıklılığı ve anlık politika/düzen güncellemeleri iyileştirildi.
- İnceleme ve Yerel Kabuk: Sınırlı 2 panelli dosya/yama bölünmeleri, daha düzenli taşma menüleri, UTF-8 çözümleme düzeltmeleri ve daha akıcı Win32 çizimi.
- Yetkili Chrome Broker: Onay yaşam döngüsü yönetimi, canlı yerel hedef oluşturma kontrolleri ve arka plan sekme güvenilirliği iyileştirildi.

### Düzeltildi

- Paketlenmiş Store kurulumlarında GDPSandbox.exe keşfi düzeltildi; temiz Windows 10 ve Windows 11 kurulumlarında izole yürütme güvenilir çalışır.
- PSEC + Hold My Beer otomasyonu altında aynı depo içi okuma izinleri düzeltildi ve fs_deny birleştirmesi sertleştirildi.
- IPC doğrulaması, sandbox Unicode yolları ve çalışma zamanı toparlanmasında denetlenen 20’den fazla kenar durum hatası giderildi.

### Güvenlik

- Fail-closed PSEC çekirdek yalıtımı, Windows DPAPI sır koruması ve sıfır geliştirici sızıntılı Store paketlemesi korundu.

## v1.0.5 (Build 1.0.5.0 · 2026-12-13 · 63.7 MB)

*Windows için GDP Core — 1.0.5*

- Depo sekmeleri arasında sürekli kaydırmak için İnceleme gezinme okuna basılı tutabilirsiniz.
- Terminal, fark önizlemesi ve yama girişi yakınlaştırma düzeyini korur. Fark önizlemesi ve yama girişine satır kaydırma (word wrap) anahtarı eklendi.
- Yama hazırlığı bağlamın sonundaki boş satırları korur; depo kontrolleri geçici erişim hatalarını daha açık bildirir.
- Arka plan Chrome araştırması çalışma sekmesini sekme çubuğunun dışında tutar.
- Paket içi Windows Python çalışma zamanı ve bağımlılıkları güncellendi.

## v1.0.4 (Build 1.0.4.0 · 2026-12-11 · 61.4 MB)

*Windows için GDP Core — 1.0.4*

### Düzeltildi

- Uzun terminal çıktısı yeni satırlar geldikçe kaydırma konumunu korur.
- İnceleme’de sürüklenen bir depo sekmesini herhangi bir kenarda bekleterek ekran dışında kalan sekmelerin ötesine taşıyabilirsiniz.
- Yerleşik istemci bir outbox kaydı artık bulunamadığında toparlanır; böylece eski kayıtlar yeni işleri engellemez.

## v1.0.3 (Build 1.0.3.0 · 2026-12-11 · 61.3 MB)

*GDP 1.0.3.0; yerel LLM çıkarım entegrasyonu, çoklu profil tarayıcı broker desteği ve kapsamlı Inspect Workbench güvenilirlik ve güvenlik iyileştirmeleri getirir.*

### Yeni

- PSEC sandbox yalıtımını bozmadan Yerel LLM Çalışma Zamanı ve Güvenli Yerel Çıkarım Broker’ı (model digest sabitleme, kalıcı kontrol noktalı toplu yürütme, kesin iptal, GPU eşzamanlılık sınırları ve Masaüstü Ayarlar kontrolleriyle Ollama desteği).
- Profil başına sekme yalıtımlı çoklu profil Yetkili Chrome Broker.
- Kapsamlı OAuth izinleri üzerinden yerel onaylı Cloudflare Pages dağıtım tanılamaları ve binding envanteri okumaları.
- Çitli Git yayın uzlaştırması ve çözülmemiş yayınlar için saklama sabitlemesi.
- Git durumu, etkinlik özeti, kontrol geçmişi ve görev bağlamı geçmişi için yerel sınırlı projeksiyonlar.

### İyileştirildi ve Düzeltildi

- SHA-256 kurcalama ve geri alma doğrulamasını kesinlikle fail-closed koruyarak Inspect Workbench kuyruk sıkıştırma sırası (en yeniden eskiye), süreçler arası blob GC kilitlemesi, blob yeniden kullanım zaman damgası yenilemesi ve depo-izole kayıp blob toparlanması düzeltildi.
- Inspect Workbench denetim düzeltmeleri: dosya bazlı Unapply hedefleme, geri alma anlık görüntü sıralaması, terminal araç çubuğu düzeni ve duyarlı Win32 kabuk geometrisi.
- Hunk geri yükleme, yama kuyruğu kalıcılığı ve literal takma ad katmanlarındaki gizlilik yer tutucu sızıntısı giderildi.
- Transport toplu kodek doğrulaması ve PSEC sandbox fs_deny birleştirmesi.

## v1.0.2 (Build 1.0.2.0 · 2026-12-07 · 59.2 MB)

*GDP 1.0.2.0; arayüz duyarlılığı, daha düşük disk I/O, gerçek zamanlı Ayarlar tutarlılığı ve çalışma zamanı güvenilirliğine odaklanır.*

### İyileştirildi

- Genel Bakış, Bağlantılar, İnceleme, Ayarlar ve Güncellemeler genelinde (daraltılmış ve genişletilmiş kenar çubuğu durumları dahil) çoklu DPI ve kompakt pencere düzenleri.
- Dengeli düğme satırlarıyla sadeleştirilen Bağlantılar araç çubuğu ve gereksiz Copy MCP URL düğmesinin kaldırılması.
- Disk yazmalarını azaltmak ve tepkiselliği artırmak için yerel işlem günlüğünün sidecar blob’larla SQLite WAL depolamasına taşınması.
- Yerel bulut ayar senkronizasyonu ve kapsamlı sıfırlama davranışı iyileştirildi.
- Web ayarları kısayolları artık doğrudan https://gdp.methe.tech/settings adresini açar.

### Düzeltildi

- Sistem tepsisi simgesi gizlendiğinde veya gösterildiğinde, ilgisiz kaydedilmemiş düzenlemeleri koruyarak tepsi menüsü ile Ayarlar arasında gerçek zamanlı senkronizasyon.
- Çok alanlı sayısal doğrulama ve güvenilir Ayarlar Uygula/Sıfırla yenilemeleri.
- Yük altında daha iyi durum tepkiselliği, zaman aşımı ile durmuş Core ayrımı, geliştirilmiş otomatik toparlanma ve daha akıllı transport geri çekilmesi (backoff).
- Canlı terminal çıktısı, genişletilmiş araç çubuğu düzeni ve korumalı kontrol ortamı güvenilirliği.

## v1.0.1 (Build 1.0.1.0 · 2026-12-03 · 52.7 MB)

*Windows için GDP Core — 1.0.1.0*

### Yeni

- Hafif Microsoft imzalı Web Yükleyici (GDP Installer.exe) ve winget destekli ilk genel Microsoft Store MSIX sürümü.
- Hesap gerektirmeden yerel Git diff önizleme, seçili yama inceleme ve güvenli uygulama akışı.
- Uyumlu uzak MCP istemcileri için isteğe bağlı hesap bağlantısı. Yerel kodlama ajanı desteği kurulu çalışma zamanına, yapılandırmaya ve politikaya bağlıdır.

### Uyumluluk

- 64-bit (x64) sistemlerde Windows 10 (derleme 19041 ve üzeri) ile Windows 11 desteği.
- Paket güncellemeleri Microsoft Store üzerinden alınır.
