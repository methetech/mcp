# Depo bağlamı toplayın ve salt okunur gruplar çalıştırın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/sinirli-depo-baglami-toplama/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/collect-bounded-repository-context/](../../en/help/help-repository-context-batches.md)  
> **MCP `doc_id`:** `help-repository-context-batches` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Tekrarlı geniş taramalar yerine görev anlık görünümü, hedefli kaynak okumaları ve Scout ile denetlenen sınırlı veri akışını kullanın.

---

## En küçük görev görünümünden başlayın

`list_repos` ile bildirilen kesin `repo_id`’yi bağlayın. Sınırlı görev görünümü için `inspect_task_context` tercih edin: depo özeti, deterministik dosya paketi, seçilen dosya içerikleri ve isteğe bağlı kontrol/kuyruk özetleri. Birleşik araç kullanılamıyorsa planlama alternatifi olarak `suggest_file_pack` kullanın; aynı paketi almak için ikisini art arda çağırmayın. Yalnızca metaveri gerekiyorsa `repo_summary` yeterlidir.

## Sınırlı kaynak okumalarını seçin

Mevcut değişiklikler için `git_status` ve kapsamlı `git_diff`; yol keşfi için `list_files`; bilinen kaynaklar için `read_file` veya `read_files`; sınırlı düz metin ya da regex eşleşmeleri için `search_repo`; bir dizin veya özellik paketi gerçekten gerekiyorsa `read_folder` veya `read_context` kullanın. Dosya, derinlik, bayt ve süre sınırlarına uyun. Atlanan dosya nedenlerini, kısmi sonuçları ve döndürülen parmak izlerini inceleyin. Eksik bağlam kaynağın bulunmadığını kanıtlamaz.

## Scout ile denetleyin ve salt okunur grubu çalıştırın

`scout_read_batch`, bağımsız sunulan bir ila sekiz salt okunur çağrının rota/yetenek uygunluğunu denetleyip katalog hash’i döndürür; hiçbir adımı çalıştırmaz. `execute_plan` ayrı, sınırlı yürütme yüzeyidir. Bağımsız okumalar read_only_v0 kullanır; Account Mode, read_only_dataflow_v1 bağlamalarını ve türlendirilmiş iç birleştirmeleri destekleyebilir; snapshot rotaları yalnızca bağımsız okumalarla sınırlı olabilir. Birleştirme anahtarlarını ve gerekli alanları koruyun; toplulaştırmalar tutulan satırları sayar, eksik değerler sıfır değildir.

Tüm depoyu yüklemek yerine alan seçimi ve sınırlı çıktı bütçesi kullanın. Her adımı, all_ok, requested_output_complete ve kısmi kaynak işaretlerini kontrol edin. Hazır Scout planı yazma yetkisi veya okumanın gerçekleştiği anlamına gelmez.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
