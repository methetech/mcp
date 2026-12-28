# GDP işlemlerini, kontrolleri ve yeniden başlatma gereksinimlerini izleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-islemlerini-ve-yeniden-baslatma-gereksinimlerini-izleme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/track-gdp-operations-and-restart-requirements/](../../en/help/help-operation-tracking-and-restart.md)  
> **MCP `doc_id`:** `help-operation-tracking-and-restart` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Kesin yama ve kontrol kimliklerini izleyin, iptal ve hatayı ayırın; değişikliklerden sonra çalışma zamanı güncelliğini değerlendirin.

---

## Kesin işlemi teşhis edin ve izleyin

`doctor_patch` diff tanılaması için bağımsız kuru çalıştırmadır; normal `submit_patch` zaten Patch Doctor ön kontrolünü yapar ve doğrulama komutları taşıyabilir. Gelen incoming kimliğini saklayın, eşleşen `inspect_operation` sonucunu veya `list_incoming_patches` kaydını inceleyin. Ön kontrol, kuyruk kabulü, uygulama, doğrulama ve yayın ayrı durumlardır.

## Kesin kontrolleri bekleyin ve okuyun

`submit_suggested_checks` ayrı kontrol paketini tek hedef depo ve sınırlı komutlarla gönderir. Kontrol kimliklerini saklayın; `list_suggested_checks` kalıcı önerileri, `list_check_runs` ise çalışma kayıtlarını listeler (detail=status komut/çıktı önizlemesini kaldırır). `await_gdp_cycle` kesin kayıtları bekler; `read_check_run_output` kayıtlı çıktıyı okur ve sonraki ofsetle artımlı okumayı sağlar. `list_activity_feed` işlem olaylarını bildirir; gizli model muhakemesi veya tüm görevin kanıtı değildir.

`cancel_operation` yalnızca kesin hedef çalışan öğe veya lane için kullanılmalıdır. İptal veya zaman aşımı hiçbir etki gerçekleşmediğini garanti etmez. Tekrar denemeden önce gerçek diff’i, komut sonuçlarını ve güncel durumu inceleyin; hatalı, iptal edilmiş, atlanmış ve bekleyen kontrolleri ayırın.

## Yeniden başlatma tavsiyesini ve güncelliği değerlendirin

`inspect_restart_requirements`, açıkça belirtilen depo göreli değişiklik yollarını sınırlı yeniden başlatma, yeniden bağlanma, önbellek geçersizleştirme ve Browser Companion yeniden yükleme tavsiyelerine ayırır; içeriksiz güncellik sayaçları verir. GDP Desktop veya Node’u yeniden başlatmaz, Gateway’i bağlamaz, eklentiyi yeniden yüklemez, önbelleği temizlemez veya yaşam döngüsü tamamlanmasını kanıtlamaz. Gereken yaşam döngüsü işlemi için uygun yetkiyi alın ve gerçek yeni çalışma zamanını ve işlevi ayrıca doğrulayın.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
