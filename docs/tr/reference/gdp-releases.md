# GDP Sürüm Notları ve Değişiklik Geçmişi

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/surum-notlari  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/releases](../../en/reference/gdp-releases.md)  
> **MCP `doc_id`:** `gdp-releases` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-26

GDP v1.0.9.0 dahil tüm yayınlanmış 9 sürümün yeni özellik, iyileştirme, hata düzeltme ve güvenlik notları.

---

Git Diff Patcher (GDP) resmi sürüm geçmişi (9 yayınlanmış sürüm). Güncel sürüm: **v1.0.9.0**.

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
