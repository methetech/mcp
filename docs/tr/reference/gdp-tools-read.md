# GDP Araçları: DEPO OKUMA VE TOPLU PLAN (14 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-read.md)  
> **MCP `doc_id`:** `gdp-tools-read` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

DEPO OKUMA VE TOPLU PLAN grubundaki 14 GDP aracı: list_repos, repo_summary, inspect_task_context, suggest_file_pack, list_files, read_file, read_files, read_folder, read_context, search_repo, git_status, git_diff, scout_read_batch, execute_plan.

---

GDP Tool Atlas grubu **DEPO OKUMA VE TOPLU PLAN** kapsamındaki **14 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## list_repos

GDP Desktop sekmelerinde açık olan yetkili kod depolarını ve kalıcı repo_id kimliklerini listeler.

- **Politika Sınırı:** Salt okunur sekme dökümüdür; yeni sekme açmaz, yetkisiz klasör taramaz veya dosya değiştirmez.
- **Girdiler:** Zorunlu parametre gerektirmez.
- **Çıktılar:** Kalıcı repo_id, depo adı, aktif sekme durumu ve konum bilgilerini içeren depo listesi.
- **İş Akışı Rolü:** Sonraki tüm araç çağrılarında doğru depoyu hedeflemek için kalıcı repo_id değerini verir.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## repo_summary

Seçili kod deposunun aktif dalını, HEAD commit özetini ve çalışma ağacı durumunu tek çağrıda özetler.

- **Politika Sınırı:** Yetkili depo sınırında salt okunur Git özeti döner; dosya değiştirmez ve doğrulama kanıtı yerine geçmez.
- **Girdiler:** İsteğe bağlı: repo_id (verilmezse aktif GDP Desktop sekmesi kullanılır).
- **Çıktılar:** Dal adı, HEAD SHA özeti, değişen/izlenmeyen dosya özeti ve depo üst verisi.
- **İş Akışı Rolü:** Okuma veya düzenleme planına geçmeden önce deponun güncel başlangıç durumunu çıkarır.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## inspect_task_context

Belirli bir yazılım görevi için Git durumunu, akıllı dosya paketi içeriklerini, kontrol/kuyruk özetlerini, runtime_policy politikasını ve sıfır yazmalı continuity_pulse ile coordination_pulse özetlerini tek seferde toplar.

- **Politika Sınırı:** Yetkili depo içinde en fazla 12 dosyayla sınırlı salt okunur özet alır; komut çalıştırmaz veya dosya yazmaz.
- **Girdiler:** Zorunlu: task_text. İsteğe bağlı: paths, max_paths (1-12), include_files, include_checks, include_queues, repo_id.
- **Çıktılar:** Depo durumu, SHA-256 parmak izli dosya içerikleri, son kontrol özetleri, kuyruk sayıları, runtime_policy, continuity_pulse ve coordination_pulse.
- **İş Akışı Rolü:** Yapay zeka istemcisini tek turda canlı kod, dosya parmak izi ve kontrol durumuna oturtan ana giriş aracı.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## suggest_file_pack

Bir görev için en yüksek sinyali veren minimal depo dosya yollarını dosya içeriği aktarmadan önerir.

- **Politika Sınırı:** Salt okunur planlama üst verisidir; dış yollara erişmez veya çalışma alanını değiştirmez.
- **Girdiler:** İsteğe bağlı: task_text, max_paths.
- **Çıktılar:** Alaka sinyalleriyle sıralanmış depo-göreli dosya yolları listesi.
- **İş Akışı Rolü:** read_files ile kesin dosyaları seçmeden önce hafif aday dosya listesi çıkarmak için kullanılır.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## list_files

Yetkili depodaki dosya yollarını alt klasör, desen, derinlik ve girdi sınırlarına göre listeler.

- **Politika Sınırı:** Yetkili depo içinde ignore kuralları, girdi sayısı ve zaman aşımı sınırlarıyla salt okunur listeleme yapar.
- **Girdiler:** İsteğe bağlı: path, pattern, recursive, max_depth, max_entries, repo_id.
- **Çıktılar:** Sıralı depo-göreli dosya yolları ve sınır aşıldıysa kısmi sonuç göstergesi.
- **İş Akışı Rolü:** Proje dizin yapısını haritalar ve hedef modül veya yapılandırma dosyalarını bulur.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## read_file

Tek bir depo dosyasını isteğe bağlı satır aralığı ve bayt üst sınırıyla okur.

- **Politika Sınırı:** Yalnızca yetkili depo kökü içinde salt okunur çalışır; yol aşımı ve dış sembolik bağlantıları engeller.
- **Girdiler:** Zorunlu: path. İsteğe bağlı: start_line, end_line, max_bytes, repo_id.
- **Çıktılar:** Dosya metin dilimi, satır aralığı, bayt boyutu ve içerik SHA-256 parmak izi.
- **İş Akışı Rolü:** Büyük kaynak dosyaların ilgili satırlarını okuyarak kusursuz yama blokları hazırlamayı sağlar.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## read_files

Bilinen birden fazla depo dosyasını tek çağrıda, belirlenen bayt sınırları içinde toplu okur.

- **Politika Sınırı:** GDP ignore listesi ve toplam bayt sınırına uyarak salt okunur toplu okuma yapar; dosya değiştirmez.
- **Girdiler:** Zorunlu: paths (dosya yolları dizisi). İsteğe bağlı: max_bytes, repo_id.
- **Çıktılar:** Dosya içerikleri, submit_patch ön kontrolünde kullanılan SHA-256 parmak izleri ve atlama gerekçeleri.
- **İş Akışı Rolü:** İlişkili arayüz, çağırıcı ve test dosyalarını tek seferde okuyup güvenli yama parmak izi üretir.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## read_folder

Belirli bir klasördeki izinli dosyaları ve alt dizin yapısını sınırlı bağlam paketi olarak okur.

- **Politika Sınırı:** Ignore kuralları ve boyut sınırları dahilinde salt okunur dizin paketi döner; dosya değiştirmez.
- **Girdiler:** Zorunlu: path. İsteğe bağlı: recursive, max_depth, repo_id.
- **Çıktılar:** Klasör ağacı, dahil edilen dosya içerikleri ve atlanan dosya nedenleri.
- **İş Akışı Rolü:** Bir özellik klasörünü veya bileşen modülünü tek adımda bütüncül olarak incelemeyi sağlar.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## read_context

Depo veya özellik alanı için ağaç yapısı, okunabilir dosyalar ve atlanan dosya gerekçelerini içeren bağlam paketi üretir.

- **Politika Sınırı:** Çalışma alanı ve bayt sınırlarını koruyan salt okunur bağlam paketleyicisidir; depo durumunu değiştirmez.
- **Girdiler:** İsteğe bağlı: path, tree_only, include_files, max_depth, repo_id.
- **Çıktılar:** Yapısal dosya ağacı, seçili dosya içerikleri ve açık atlanan dosya dökümü.
- **İş Akışı Rolü:** Yabancı bir alt sistemi düzenleme öncesi mimari açıdan hızla kavramak için kullanılır.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## search_repo

Yetkili depo dosyalarında en fazla beş düz metin veya düzenli ifade sorgusunu klasör ve dosya filtresiyle arar.

- **Politika Sınırı:** Dosya boyutu, eşleşme sayısı ve zaman aşımı sınırlarıyla salt okunur arama yapar; dosya yazmaz.
- **Girdiler:** Zorunlu: query. İsteğe bağlı: additional_queries (4 adede kadar), regex, case_sensitive, path, file_pattern, max_results, repo_id.
- **Çıktılar:** Eşleşen dosya yolları, satır numaraları, kod önizlemeleri ve sınır aşıldıysa kısmi tarama bayrağı.
- **İş Akışı Rolü:** Refaktör öncesinde sembol tanımlarını, import zincirlerini ve tüm kullanım noktalarını izler.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## git_status

Seçili deponun aktif dalını, HEAD commitini ve staged, unstaged ile izlenmeyen dosya durumlarını okur.

- **Politika Sınırı:** Salt okunur Git durum sorgusudur; stage, commit veya dosya değişikliği yapmaz.
- **Girdiler:** İsteğe bağlı: repo_id.
- **Çıktılar:** Dal adı, HEAD SHA, upstream takip bilgisi ve kategorilenmiş değişen dosya listeleri.
- **İş Akışı Rolü:** Yama veya Git yayını öncesinde paralel IDE değişikliklerini ve kirli çalışma ağacını tespit eder.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## git_diff

Seçili depodaki staged veya unstaged değişikliklerin birleşik Git diff çıktısını ya da kısa istatistiğini okur.

- **Politika Sınırı:** Salt okunur diff incelemesidir; değişiklik uygulamaz, sıfırlamaz veya dosyaları düzenlemez.
- **Girdiler:** İsteğe bağlı: path, staged (boolean), stat_only (boolean), repo_id.
- **Çıktılar:** Birleşik diff blokları veya dosya bazlı ekleme/silme istatistik özeti.
- **İş Akışı Rolü:** Kontrol çalıştırmadan veya Git yayını istemeden önce satır satır yerel değişiklikleri inceler.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## scout_read_batch

1 ila 8 salt okunur araçtan oluşan toplu bir sorgunun execute_plan ile tek seferde çalıştırılıp çalıştırılamayacağını denetler.

- **Politika Sınırı:** Salt okunur uygunluk ön kontrolüdür; hiçbir adımı çalıştırmadan önerilen rota ve katalog özetini döner.
- **Girdiler:** Zorunlu: steps (1-8 salt okunur adım). İsteğe bağlı: discovered_catalog_sha256.
- **Çıktılar:** Uygunluk kararı, önerilen yürütme rotası, gereken yetenekler ve native_catalog_sha256 özeti.
- **İş Akışı Rolü:** Yüksek verimli execute_plan çağrısı kurmadan önce toplu okuma uyumluluğunu doğrular.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)

## execute_plan

Bağımsız sunulan 1 ila 8 salt okunur GDP aracını (46 desteklenen işlem) alan daraltma (project, project_items), toplulaştırma ve Hesap Modunda aynı depo içi read_only_dataflow_v1 bağlama/birleştirme yetenekleriyle tek grupta yürütür.

- **Politika Sınırı:** Yalnızca kapalı salt okunur araç listesini kabul eder; yazma, terminal veya gizli işlemleri kesin olarak reddeder.
- **Girdiler:** Zorunlu: calls (kardeş project/project_items/bind alanlı 1-8 tipli okuma adımı). İsteğe bağlı: promote_steps, join, mode, max_promoted_bytes, catalog_sha256, goal.
- **Çıktılar:** Adım bazlı daraltılmış çıktılar, all_ok, requested_output_complete ve kısmi kaynak bayraklarını içeren tekil kanıt nesnesi.
- **İş Akışı Rolü:** 8 ayrı yapay zeka turu gerektiren kod keşfini tek bir hızlı ve deterministik tura indirir.
- **Kullanım rehberi:** Depo bağlamı toplayın ve salt okunur gruplar çalıştırın (`help-repository-context-batches`)
