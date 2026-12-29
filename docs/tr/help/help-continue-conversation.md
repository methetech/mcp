# Uzun bir konuşmaya yeni sohbette devam edin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/uzun-konusmaya-yeni-sohbette-devam-etme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/continue-a-long-conversation/](../../en/help/help-continue-conversation.md)  
> **MCP `doc_id`:** `help-continue-conversation` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Devir notu yeni sohbetin kaldığınız yerden başlamasına yardımcı olur. Hâlâ geçerli olan bilgileri güncel depodan ve sonuçlardan kontrol edin.

---

## Aktaracağınız bağlamı seçin

Hedefi, depoyu, doğrulanmış değişiklikleri, gerçekten çalışmış kontrolleri ve bekleyen ilk adımı özetleyin. İlgisiz veya hassas içeriği çıkarın.

GDP’de **Task** tamamlamak istediğiniz işi, **Lane** bu işin zaman içindeki devamlılığını, **Segment** ise Lane’in bir devam bölümünü tanımlar. Kaydedilmiş bir checkpoint tüm sohbetin kopyası değil, gözlemlenebilir iş durumunun sınırlı bir özetidir.

Yetkili MCP istemcinizde devamlılık araçları varsa yeni sohbete geçmeden önce asistandan mevcut Task ve Lane için bir checkpoint kaydetmesini isteyin. `checkpoint_context` aracı hedefi, kısıtları, kararları, değişen dosya yollarını, kanıt referanslarını, çözümlenmemiş sorunları ve kesin sonraki adımı kaydeder. Kaydın `inspect_continuity` veya `recall_context` ile doğrulanmasını isteyin.

Örneğin şöyle isteyebilirsiniz: "Bu görev için doğrulanmış değişiklikleri, bekleyen kontrolleri ve kesin sonraki adımı içeren bir GDP checkpoint’i kaydet. Kaydedildiğini doğrula."

Araç şemasında ayrı bir changed_paths alanı yoktur. Dosya yolları devir için önemliyse otomatik kaydedildiklerini varsaymayın; latest_checkpoint metnine veya important_references listesine ekleyin.

## Devam etmeden önce yeni sohbeti kontrol edin

Uyumlu MCP istemcinizde yeni bir sohbet başlatın ve GDP’ye yetkili hesabınız ve çalışma alanınızla bağlanın. Örneğin "Bu depodaki kayıtlı GDP dokümantasyon görevimi bul ve son checkpoint’inden devam et" diyerek görevinizi bulmasını isteyin.

Varsa `discover_contexts` aracıyla tek bir depoda (`repo_id`), belirli bir depo kümesinde (`repo_ids`) veya tüm yetkili çalışma alanlarında (`scope="all_authorized"`) kayıtlı işler aranabilir. Başlık benzerliği yerine kesin kimlikle `inspect_continuity` üzerinden doğru Task, Lane ve checkpoint doğrulanır; ardından `resume_context` kaydedilmiş bağlamı getirebilir (ve birden çok depoya yayılan işlerde `add_repo_ids` ile onaylı eşlikçi depoları bağlayabilir). Desteklenen ve kimliği doğrulanmış yeni sağlayıcı sohbeti aynı Lane’in yeni bir Segment’i olabilir.

Getirilen hedefi, kısıtları, kanıtları ve sonraki adımı niyetinizle karşılaştırın. Devam etmeden önce cihazı, depoyu, dalı, güncel değişiklikleri ve sonucu beklenen işlemlerin kayıtlarını yeniden kontrol edin.

İstemci devamlılık araçlarını sunmuyorsa, hesabınız kayda erişemiyorsa veya eşleşen checkpoint bulunamıyorsa incelenmiş manuel devir notunu kullanın. Hedef sohbeti açın, özeti yapıştırın ve göndermeden önce içeriğini kontrol edin. Eksik checkpoint’i önceki işlemin başarısız olduğunun kanıtı olarak değerlendirmeyin.

## Yön değiştiyse yeni bir iş olarak tarif edin

Amaç değiştiyse yeni hedefi açıkça yazın ve mevcut Task ile Lane’den ayrı tutun. Devamlılık aynı esas işi sürdürmek içindir; benzer başlıklı, ilgisiz başka bir görevi devralmak için değildir.

Kaydedilmiş bağlam bilgi taşır, yürütme yetkisi taşımaz. Kimlik bilgileri, depo onayları, iş sahipliği ve süreli yetkiler devredilmez. Bir yamanın, kontrolün, push’un veya canlı yayının başarılı olduğunu da kanıtlamaz. Sonucu belirsiz bir işlemi otomatik olarak yinelemek yerine o işlemin mevcut kaydını inceleyin.

Kayıtlı görevi ancak istenen sonucun doğrulanmasından sonra tamamlandı olarak işaretleyin. Sohbetin bitmesi veya tamamlanma kaydı tek başına işin başarıyla sonuçlandığının kanıtı değildir.

`complete_context` aracını yalnızca istenen sonuç doğrulandıktan sonra, kesin Lane ve Task kimliği ile mevcut, eşleşen checkpoint kimliği kullanarak çağırın. Kaydedilmiş durumun değişmesi yürütme veya tamamlanma kanıtı değildir.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
