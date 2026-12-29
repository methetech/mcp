# GDP Araçları: YEREL MODELLER VE UYGULAMALAR (5 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-local-ai.md)  
> **MCP `doc_id`:** `gdp-tools-local-ai` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

YEREL MODELLER VE UYGULAMALAR grubundaki 5 GDP aracı: local_model, inspect_local_app, manage_local_app_session, manage_local_app_assets, run_local_app_script.

---

GDP Tool Atlas grubu **YEREL MODELLER VE UYGULAMALAR** kapsamındaki **5 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## local_model

Kurulu Ollama modellerini keşfeder, özetlerini inceler, tekli veya kalıcı toplu çıkarım yürütür; işleri gözler, sürdürür veya iptal eder.

- **Politika Sınırı:** Bağlı düğüm yerel çıkarıma izin vermeli; veri modu paylaşımı belirler. İptal işi kesebilir; output_path dosyanın üstüne yazabilir.
- **Girdiler:** action; işleme göre repo_id, provider, model, messages, expected_digest, data_mode, output_path, job_id.
- **Çıktılar:** Model üst verisi, iş durumu, sonuç veya yerel artefakt.
- **İş Akışı Rolü:** Modeli keşfet ve sabitle, çıkarım veya toplu iş başlat, gözle, sonucu oku.
- **Kullanım rehberi:** Ollama ve local_model ile yerel yapay zekâ modellerini kullanın (`help-local-model-ollama`)

## inspect_local_app

Kurulu Blender, Unity, Unreal Engine veya Godot profillerini, oturumları, sahne üst verisini ve görünüm görüntülerini keşfeder ve inceler.

- **Politika Sınırı:** Salt okunur; uygun düğüm, onaylı çalışma alanı ve kurulu desteklenen uygulama gerekir. Profilin bulunması belirli bir işlemin çalıştığını garanti etmez.
- **Girdiler:** app, operation (discover, status, list_sessions, inspect_scene, look, snapshot); gerektiğinde repo_id, session_id.
- **Çıktılar:** Kurulum, politika/oturum durumu, sahne tanıları, isteğe bağlı PNG.
- **İş Akışı Rolü:** Uygulamayı değiştirmeden önce kesin çalışma zamanını keşfet.
- **Kullanım rehberi:** Unity, Unreal Engine ve Godot ile çalışın (`help-local-app-game-engines`)

## manage_local_app_session

GUI/headless oturum başlatır, yetkili yerel loopback oturumuna bağlanır veya yönetilen oturumu durdurur.

- **Politika Sınırı:** Yerel politika ve çalışma alanı izinleri geçerlidir; durdurma kaydedilmemiş işi kesebilir.
- **Girdiler:** app, operation (launch, attach, stop); gerektiğinde repo_id, mode, session_id, scene_file veya port.
- **Çıktılar:** Oturum ve yaşam döngüsü durumu.
- **İş Akışı Rolü:** İşlem öncesi kesin uygulama oturumuna bağlan.
- **Kullanım rehberi:** Unity, Unreal Engine ve Godot ile çalışın (`help-local-app-game-engines`)

## manage_local_app_assets

Kaynak doğrulama seçenekleriyle çalışma alanı varlıklarını içe/dışa aktarır, sahne kaydeder, motor derlemelerini veya testlerini başlatır ya da izler.

- **Politika Sınırı:** Yol sınırı ve politika denetimli yazma; çalışma alanında dosya oluşturabilir veya üzerine yazabilir.
- **Girdiler:** app, operation (import_asset, export_asset, save_scene, build); repo_id, session_id, yollar ve işleme özgü seçenekler.
- **Çıktılar:** Varlık/derleme sonucu, durum ve desteklenen kaynak manifestleri.
- **İş Akışı Rolü:** Desteklenen dışa aktarımları önizle, çıktı ve özetleri doğrula.
- **Kullanım rehberi:** Unity, Unreal Engine ve Godot ile çalışın (`help-local-app-game-engines`)

## run_local_app_script

Desteklenen Blender, Unity, Unreal veya Godot oturumlarında sınırlı uygulamaya özgü betik yürütür; isteğe bağlı görünüm yakalar.

- **Politika Sınırı:** Sahne durumunu veya dosyaları değiştirebilir; yerel onay, PathFence ve Emergency Pause geçerlidir.
- **Girdiler:** Zorunlu app ve code; isteğe bağlı repo_id, session_id, oneshot, look_after.
- **Çıktılar:** Betik sonucu ve isteğe bağlı görünüm PNG.
- **İş Akışı Rolü:** Sınırlandırılmış içerik üretimi yap ve sonucu incele.
- **Kullanım rehberi:** Unity, Unreal Engine ve Godot ile çalışın (`help-local-app-game-engines`)
