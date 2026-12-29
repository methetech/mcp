# Korumalı alan, yol çiti ve Git hatalarını giderin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/sandbox-ve-git-hatalarini-gidermek/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/troubleshoot-sandbox-and-git-errors/](../../en/help/help-troubleshoot-git-and-sandbox-errors.md)  
> **MCP `doc_id`:** `help-troubleshoot-git-and-sandbox-errors` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Wsl/E_ACCESSDENIED (4294967295), invalid_argv0, bubblewrap sınama hataları, yol çiti engelleri, satır uyuşmazlıkları ve engellenen Git yayınlama kontrolleri için doğrulanmış çözümler.

---

## Windows PSEC, WSL2 ve Linux/macOS korumalı alan hatalarını çözün

GDP, çekirdek korumalı alanı (sandbox) reddini genel bir komut hatası gibi gizlemez. Kontrol kaydındaki arka uç etiketini ve kesin hata aşamasını okuyun:

- **`windows_psec_v1` üzerinde `Wsl/E_ACCESSDENIED` (çıkış `4294967295`):** Windows, AppContainer süreçlerinin WSL2 COM/ALPC servisine ulaşmasını engeller. Küresel izolasyon profilinizi gevşetmeyin; bunun yerine `gdp wsl-broker grant --repo <id|yol> --distro <ad> --user <linux-kullanici>` ile depo kapsamlı, root olmayan izin verin ve çalıştırmanın `host_wsl_broker_v1` arka ucuna geçtiğini doğrulayın.
- **`Kernel sandbox refused launch (phase=invalid_argv0)`:** Gerçek bir yürütülebilir program yerine kabuk yerleşik komutu (`clear`, `cd`, `dir` veya `&&` / `|` zincirleri) doğrudan gönderildiğinde oluşur. GDP yalnızca kabuksuz, sınırlandırılmış programları doğrudan çalıştırır; açık program komutları (`git status`, `npm test`, `pytest`) kullanın veya terminal hattını temizlemek için `Ctrl+L` / `gdp checks clear` kullanın.
- **`bubblewrap (bwrap) not installed` veya `unprivileged user namespaces disabled` (Linux):** Paket yöneticinizden `bubblewrap` kurun ve `/proc/sys/kernel/unprivileged_userns_clone` değerinin kullanıcı ad alanlarına izin verdiğini doğrulayın; kısıtlı kapsayıcı ortamlarında bilinçli olarak `native_guarded` profilini seçin.
- **`LOCAL_POLICY_DENIED` veya `network_required` engeli:** **Acil Duraklatmanın** kapalı olduğunu, komut önekinin **Engellenen Komutlar** listesinde bulunmadığını ve komut dış ağ gerektiriyorsa (örneğin paket indirme) `automation.sandbox_allow_network` ayarının açık olup `fortress` izolasyonunun etkin olmadığını doğrulayın.
- **`windows_psec_v1` içinde yerel `workerd`, Miniflare, Wrangler veya `esbuild` SQLite testleri:** GDP `1.0.13.0+` sürümü kapsamlı sanal sürücü kökü ve kısa AppContainer geçici dizinini otomatik sağladığından yerel Cloudflare Workers/Pages D1 testleri üst dizin yalıtımı gevşetilmeden Çekirdek PSEC içinde çalışır. Özel bir test aracı `%TEMP%` dışında onaylanmamış bir dizin zorluyorsa geçici klasör bayrağını depo içi bir çalışma dizinine yönlendirin.

## Yol çiti ve korunan dosya retlerini giderin

Bir dosya okuması, eklenen varlık veya gelen yama diske dokunmadan yol çiti (`PathFence`) hatasıyla reddedildiğinde şu nedenleri kontrol edin:

- **Engellenen hassas dosya veya uzantı:** `.env`, `.env.*`, `.dev.vars`, `id_rsa`, `credentials.json`, `.npmrc`, `kubeconfig` ve özel anahtar uzantıları (`.pem`, `.key`, `.pfx`, `.p12`, `.kdbx`) otomatik olarak yalıtılır; uzaktan okunamaz ve yama uygulanamaz.
- **Korunan Git/GDP kontrol dosyası:** Otomatik yamaların `.gdpignore`, `.gitattributes` veya `.gitmodules` dosyalarını değiştirmesine izin verilmez; bu dosyaları yerel düzenleyicinizde el ile güncelleyin.
- **Üst dizin kaçışı, sembolik bağlantı veya NTFS birleşim noktası engeli:** `..` içeren göreli yollar, mutlak yollar, Windows sürücü/UNC önekleri, sembolik bağlantılar veya onaylı depo kökü dışına çıkan NTFS birleşim noktaları koşulsuz reddedilir. Her hedefin onaylı depo kökü içinde kaldığından emin olun.
- **`.gdpignore` dışlaması:** Hedef dosyanın deponuzdaki `.gdpignore` kurallarından biriyle eşleşmediğini kontrol edin.

## Git yama, değişiklik bloğu ve yayınlama hatalarından kurtulun

Bir yama veya seçici Git yayınlama adımı ön kontrol aşamasında reddedildiğinde körü körüne tekrar denemek yerine kesin hatayı okuyun:

- **`Hunk #N failed` / bağlam uyuşmazlığı (`patch_rejected`):** Yama oluşturulduktan sonra hedef dosya diskte değişmiştir (örneğin elle düzenleme veya yeni bir commit nedeniyle). `read_file` ile güncel dosya içeriğini okuyun, canlı çalışma ağacına göre temiz bir birleşik fark yeniden üretin ve uygulamadan önce **Yama Doktoru** (`git apply --check`) ile doğrulayın.
- **`git push` veya `request_git_publication` için `blocked_by_profile`:** Zorlamasız `git push` ve gözetimsiz seçici yayınlama için **Hold My Beer** (`hold_my_beer`) profili veya açık yerel onay gerekir. Yıkıcı komutlar (`git push --force`, `git reset --hard`, `git clean -fdx`) tüm profillerde kalıcı olarak engellidir.
- **Seçici yayınlama sırasında kirli çalışma ağacı veya sahnelenmiş çakışma:** İncele’de veya `gdp repo status` ile `git status` çıktısını kontrol edin, `paths` listesinin yalnızca hedeflediğiniz dosyaları kapsadığını doğrulayın ve `request_git_publication` çağrısından önce `probe_git_publication_admission` çalıştırın.
- **`gateway_result_timeout`:** Uzak çağrı aktarım yanıtını beklerken zaman aşımına uğramıştır; bu yerel komutun başarısız olduğu veya durduğu anlamına **gelmez**. Değişiklik yapan bir işlemi tekrar denemeden önce mutlaka `inspect_operation` veya `gdp checks list` ile canlı yerel durumu kontrol edin.

> **Yüzey:** `cross-surface` · **Kategori:** `troubleshooting` · **Kaynak Doğrulama:** 2026-12-30
