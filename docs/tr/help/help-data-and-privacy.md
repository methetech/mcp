# GDP’de veri akışı ve paylaşım

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-veri-akisi-ve-gizlilik/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/gdp-data-flow-and-privacy/](../../en/help/help-data-and-privacy.md)  
> **MCP `doc_id`:** `help-data-and-privacy` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

GDP; depo, yerel model ve yerel uygulama işlerini bilgisayarınızda yürütür. Hesaba bağlı MCP ve GDP Web oturumları seçili çalışma alanı verilerini açık gizlilik ve maskeleme kurallarıyla aktarır.

---

## İşin uzak bağlantı kullanıp kullanmadığını kontrol edin

Hesapsız yerel yama çalışmasında depo verileri bilgisayarınızda kalır. Hesaba bağlı MCP veya **[GDP Web](https://gdp.methe.tech)** oturumlarında yönetilen Gateway istekleri ve seçili depo bağlamını ya da sonuçlarını—dosya içerikleri, diff’ler, yama durumu ve kontrol çıktısı dahil—aktarır. Hesaba bağlı çalışma alanı eşitlemesi, onaylı bir depo değiştiğinde sınırlı bir anlık görüntü gönderir (en fazla 200 dosya kaydı ve ikili olmayan en fazla 80 metin dosyası; dosya başına 32 KiB, toplamda 360 KiB sınırı); buna izlenen ve uygun izlenmeyen dosyalar da dahil olabilir.

GDP yükleme öncesinde dosya içeriğini ve durum/diff metnini yerel gizlilik ayarlarından ve özel terim maskelemesinden geçirir (**Settings → Privacy Context...**: varsayılan `practical`, genişletilmiş `strict` veya `off`). Maskeleme ek bir savunma katmanıdır ancak her sırrın mutlaka yakalanacağını garanti etmez—eşitlemeyi açmadan önce gizlilik modunuzu ve içeriği inceleyin.

Geçici araç çağrısı yükleri ile bilinçli saklanan kayıtlar ayrıdır. Gateway nihai sonucu hazırladığında yanıtı MCP istemcisine döndürmeden önce geçici çağrı satırındaki argüman, sonuç ve hata yükü alanlarını temizler. Korunmayan nihai çağrı satırları 5 dakikalık eşikle, görev geçmişi ve kontrol özeti kayıtları 30 günlük eşikle temizlenir; imzalı düğüm teslimat kayıtları ve Account Mode devamlılık checkpoint’leri (depo başına en fazla 500 satır) ayrı tutulur. Checkpoint’lere veya istemlere asla parola, erişim token’ı ya da özel anahtar koymayın. Hesap düzeyindeki veri talepleri için [Gizlilik Politikası](https://methe.tech/gizlilik-politikasi) sayfasındaki iletişim yolunu kullanın.

> Özel proje kodlarını açmadan önce uzak bağlantıları bir test deposuyla deneyin.

**Görsel araçları, yerel modeller, yerel uygulamalar ve geri bildirim.**

- **`local_model` (`local.inference.v1`):** Çıkarımı doğrudan yerel bilgisayarınızda Ollama üzerinde yürütür. Uzak istemciye ne döneceğini açık gizlilik modları belirler: `metadata_only` metin olmadan yalnızca çalışma istatistiklerini döndürür, `local_artifact` çıktıyı onaylı depo içine yazar, `remote_response` ise sınırlı model çıktısını çağırana iletir.
- **Yerel uygulama araçları (`inspect_local_app`, `manage_local_app_session`, `manage_local_app_assets`, `run_local_app_script` — `local.app_bridge.v1`):** Yerel masaüstü uygulamalarını (örneğin Blender, Unity, Unreal Engine veya Godot) **gizli değişkenleri temizlenmiş alt ortamla** başlatır (API anahtarları ve kimlik bilgisi ortam değişkenleri aktarılmaz), betiklerin onaylı depo dışına taşmaması için **`PathFence`** dosya hazırlığını zorunlu kılar ve canlı oturum RPC iletişimini dış ağ köprüsü olmadan yalnızca **`127.0.0.1` loopback** ile sınırlar.
- **`feedback`:** Yalnızca kullanıcının açık talebiyle hata veya özellik bildirimi gönderir ve gönderim öncesinde otomatik gizli veri ile yerel dosya yolu maskelemesi uygular.
- **Görsel araçları (`submit_image_asset` / `transform_image_asset`):** Yalnızca paylaşmayı kabul ettiğiniz görselleri uygun bir rotadan gönderin; inceleme kaydı oluşturmak, yerelde açıkça uygulanmadıkça diskteki depo dosyasını değiştirmez veya silmez.

## İşi hedef depoyla sınırlayın

1. Yalnızca paylaşmak istediğiniz tam Git deposu kökünü veya proje klasörünü onaylayın. Uzak istemciden dosya okumasını veya araç çalıştırmasını istemeden önce seçili GDP düğümünü ve çalışma alanını doğrulayın.
2. Sonuçları **Inspect** veya **GDP Web** üzerinden kontrol edin—yerelde çalışan komutlar bile stdout/stderr çıktısında hassas ortam bilgisi veya yerel dosya yolu yazdırabilir.

## Göndereceğiniz veya yayımlayacağınız içeriği inceleyin

- Yama veya ZIP arşivi paylaşmadan önce içeriğini açıp kontrol edin; izlenen dosyalarla uygun izlenmeyen dosyalar dahil olabilir.
- Ekran görüntüsü paylaşmadan önce gerektiğinde hesap e-postasını, yerel kullanıcı adlarını/yollarını, terminal çıktısını ve özel kaynak kodunu gizleyin.
- Kimlik bilgilerini, `.env` sırlarını ve özel anahtarları istemlerden, checkpoint’lerden ve dışa aktarımlardan uzak tutun.

> **Yüzey:** `cross-surface` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-28
