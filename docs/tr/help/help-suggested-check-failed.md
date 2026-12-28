# Önerilen kontrol başarısız oldu veya çalışmadı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/suggested-check-failed-oldu-veya-calismadi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/suggested-check-failed-or-did-not-run/](../../en/help/help-suggested-check-failed.md)  
> **MCP `doc_id`:** `help-suggested-check-failed` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

GDP Desktop veya GDP Web’de doğru depoyu açın; gerçek nedeni bulmak için kontrol kimliğini, sandbox arka ucunu ve çıkış meta verilerini inceleyin.

---

## Kontrolü seçili depoda bulun

1. GDP Desktop **Inspect** veya **[GDP Web](https://gdp.methe.tech)** içinde öneriyi alan depoyu seçip terminal panelini açın.
2. Bekleyen işlere ve canlı akan çıktıya bakın. Kuyruktaki bir kontrol henüz yürütülmemiş ve bir çıkış kodu üretmemiştir.

## Çıktıyı, çıkış durumunu ve sandbox arka ucunu okuyun

1. Tam kontrol kimliğini inceleyin (MCP’de `read_check_run_output` veya Inspect / GDP Web günlükleri). Gerçek bir test hatasını eksik yürütülebilir dosyadan, işletim sistemi sandbox reddinden veya politika engelinden ayırın.
2. Bildirilen `sandbox_backend` ve hata aşamasını dikkatle kontrol edin:
   - **Windows WSL2 / Docker (`windows_psec_v1` içinde `wsl.exe` hatası):** Windows çekirdek AppContainer izolasyonu (`windows_psec_v1`) iç içe WSL2 / Docker sanallaştırma köprülerini bilinçli olarak engeller. Sandbox güvenliğini gevşetmek yerine, o onaylı depo için yerelde `gdp wsl-broker` ile depo bazlı WSL aracı yetkisi (`host_wsl_broker_v1`) tanımlayın.
   - **PowerShell `ExecutionPolicy` engelleri:** Yerel bir `.ps1` betiği PowerShell yürütme politikası nedeniyle engelleniyorsa tam hatayı inceleyip yerel politikanızın izin verdiği açık yorumlayıcıyı veya imzalı betiği kullanın.
   - **Windows 10 `GDPSandbox.exe` yardımcı hataları:** Windows 10 sürümünüzün `19041+` olduğunu doğrulayın ve çekirdek izolasyonu sağlığını görmek için `gdp doctor` çalıştırın.
   - **PSEC içinde kardeş depo veya sanal sürücü yolunda `ENOENT`:** Dosyayı kendi onaylı deposunda kontrol edin. Canlı kontrol şeması `read_only_repos` desteği sunuyorsa yalnızca gereken kaynak repo kimliklerini isteyin ve açık `@gdp-ro:<name|id>` kaynak kökü parametreleri kullanın. İzolasyon içinde `../sibling` yolunun çalıştığını varsaymayın veya korumayı devre dışı bırakmayın. Doğrulama kontrollerini çalıştırma rehberine bakın.
3. MCP kontrol gruplarında her komutun kabul durumunu, sonucunu ve çıkış kodunu ayrı ayrı okuyun; sıralı fail-fast hata sonrası kalan komutları durdurur, paralel lane’ler ise bağımsız tamamlanır.

## Çalışmadıysa yerel politikayı ve onayları kontrol edin

1. Deponun onaylı ve seçili olduğunu doğrulayın. Otomatik çalışmasını bekliyorsanız deponun **Auto-Run** düğmesini, etkin otomasyon profilini (**Manual**, **Assisted**, **Scoped Autopilot** veya **Hold My Beer**) ve **Emergency Pause All** durumunu kontrol edin.
2. Settings (Desktop veya GDP Web) altında **Global Allowed Commands** ve **Blocked Commands** listelerine bakın. İzin verilmemiş komutlar açık onay bekler; **Blocked Commands**, izin listesinde eşleşme olsa bile her zaman önceliklidir.

## Nedeni giderdikten sonra yeniden deneyin—veya hatayı bildirin

1. Başarısız testi, çalışma ortamını veya dar kapsamlı aracı/politika gereksinimini GDP güvenlik sınırlarını devre dışı bırakmadan giderin. Yeniden göndermeden önce bekleyen kontrol kimliğini netleştirin veya **Run** ile tek bir elle kontrol çalıştırın.
2. Yeni sonucu yama durumundan ayrı değerlendirin. Terminali temizlemek (`Ctrl+L`) yalnızca ekrandaki çıktıyı siler. Tekrarlanabilir bir GDP çalışma zamanı veya sandbox hatasıyla karşılaşırsanız, GDP Desktop’taki **Feedback** düğmesinden veya bağlı asistanınızdan açıkça `feedback` aracıyla gizli verileri maskelenmiş bir rapor göndermesini isteyerek bildirebilirsiniz.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- Masaüstü Terminal Kokpiti’nde (`Ctrl+3`) kesin çıkış kodlarını, ANSI hata çıktısını ve koruma katmanını (`windows_psec_v1` PSEC çekirdek kafesi veya WSL2 için isteğe bağlı `gdp wsl-broker`) inceleyin.
- Aynı yapılandırılmış denetim koşularını GDP Web Terminal’de görmek için sağa kaydırın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS’taki denetimler **macOS Seatbelt** (`sandbox-exec`) sınırı içinde çalışır; başarısız hücreyi açıp çıkış kodunu ve politika reddi farkını görmek için GDP Web **Terminal**’i kullanın.
- Bekleyen denetimleri onaylayabilir veya düzeltilmiş komutları doğrudan GDP Web Terminal’den yeniden çalıştırabilirsiniz.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux’taki denetimler **bubblewrap (`bwrap`)** izolasyonu içinde çalışır; hata çıktısını (stderr), çıkış kodunu ve koruma katmanı (sandbox) bilgisini okumak için GDP Web **Terminal**’de ilgili koşuyu genişletin.
- Dağıtımınızda `bwrap` ön koşullarını doğrulamak gerekirse `gdp doctor` çalıştırın.

> **Yüzey:** `desktop` · **Kategori:** `troubleshooting` · **Kaynak Doğrulama:** 2026-12-07
