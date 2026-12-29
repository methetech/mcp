# GDP Araçları: SÜREKLİLİK, KOORDİNASYON VE AJANLAR (15 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-coordinate.md)  
> **MCP `doc_id`:** `gdp-tools-coordinate` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

SÜREKLİLİK, KOORDİNASYON VE AJANLAR grubundaki 15 GDP aracı: discover_contexts, inspect_continuity, resume_context, checkpoint_context, complete_context, recall_context, inspect_workspace_coordination, manage_workspace_coordination, inspect_team_discussions, manage_team_discussions, inspect_workspace_chronicle, await_workspace_chronicle, prepare_planning_roles, assign_worker_scope, external_agent.

---

GDP Tool Atlas grubu **SÜREKLİLİK, KOORDİNASYON VE AJANLAR** kapsamındaki **15 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## discover_contexts

Tek bir depoda, birden çok repo_ids listesinde veya tüm yetkili çalışma alanlarında (scope="all_authorized") kayıtlı çalışma bağlamlarını (görevler, çalışma hatları ve son kontrol noktaları) arar ya da listeler.

- **Politika Sınırı:** Salt okunur süreklilik dizinidir; hiçbir görevi sürdürmez, değiştirmez veya çalıştırmaz.
- **Girdiler:** İsteğe bağlı: query, repo_id, repo_ids, scope ("single_repo" | "all_authorized"), limit, cursor, include_terminal.
- **Çıktılar:** Eşleşen lane_id, task_id, bağlı repo_ids listesi, başlıklar, durum bayrakları ve son kontrol noktası bağlantıları.
- **İş Akışı Rolü:** Farklı sohbet veya cihazlardaki tek ya da çok depolu önceki işi inspect_continuity veya resume_context öncesi bulur.
- **Kullanım rehberi:** Uzun bir konuşmaya yeni sohbette devam edin (`help-continue-conversation`)

## inspect_continuity

Seçili depodaki kalıcı Lane kaydını, aktif Segmenti, soy zincirini ve en son anlam kontrol noktasını okur.

- **Politika Sınırı:** Salt okunur süreklilik incelemesidir; yeni segment açmaz veya eski çalıştırma yetkilerini taşımaz.
- **Girdiler:** İsteğe bağlı: lane_id, task_id, repo_id.
- **Çıktılar:** Lane üst verisi, segment geçmişi, aktif hedef, kararlar ve son kontrol noktası özeti.
- **İş Akışı Rolü:** Mevcut bir çalışma hattını sürdürmeden önce devir geçmişini ve son kararları inceler.
- **Kullanım rehberi:** Uzun bir konuşmaya yeni sohbette devam edin (`help-continue-conversation`)

## resume_context

Kalıcı bir GDP çalışma hattını yeni bir yapay zeka sohbetinde kaldığı yerden sürdürür, add_repo_ids ile eşlikçi depolar bağlar veya çok depolu yeni bir hat başlatır.

- **Politika Sınırı:** Yalnızca süreklilik üst verisi günceller; eski kimlik bilgileri, depo izinleri veya onay yetkileri asla devralınmaz.
- **Girdiler:** İsteğe bağlı: lane_id, task_id, task_title, current_goal, next_action, acceptance_criteria, bootstrap_if_missing, role, repo_id, repo_ids, add_repo_ids.
- **Çıktılar:** Aktif lane_id, segment_id, bağlı repo_ids listesi, taşınan karar/kısıt özeti ve kesin sonraki adım.
- **İş Akışı Rolü:** Uzun mühendislik işlerini bağlam kaybetmeden yeni sohbet pencerelerine taşır.
- **Kullanım rehberi:** Uzun bir konuşmaya yeni sohbette devam edin (`help-continue-conversation`)

## checkpoint_context

Aktif çalışma hattında hedef, kararlar, elenen seçenekler, varsayımlar, plan, eşlikçi add_repo_ids depoları ve sonraki adımı kalıcı kontrol noktası olarak kaydeder.

- **Politika Sınırı:** Yalnızca gözlemlenebilir görev durumunu kaydeder; gizli düşünce akışı tutmaz ve depo yetkisi vermez.
- **Girdiler:** İsteğe bağlı: checkpoint_id, current_goal, current_plan, decisions, assumptions, important_references, add_repo_ids, repo_id.
- **Çıktılar:** Kaydedilen checkpoint_id, sürüm sırası, bağlı repo_ids listesi ve kalıcı hat özeti.
- **İş Akışı Rolü:** Model, istemci veya sohbet değiştirmeden önce temiz devir kontrol noktası bırakır.
- **Kullanım rehberi:** Uzun bir konuşmaya yeni sohbette devam edin (`help-continue-conversation`)

## complete_context

Kayıtlı bir GDP süreklilik görevini lane ID, task ID ve mevcut bir kontrol noktası kimliğiyle tamamlandı olarak işaretler.

- **Politika Sınırı:** Yalnızca görev süreklilik durumunu günceller; kod doğrulamaz, komut çalıştırmaz veya yama uygulamaz.
- **Girdiler:** Zorunlu: lane_id, task_id, checkpoint_id. İsteğe bağlı: reason, repo_id.
- **Çıktılar:** İlgili checkpoint_id kaydına bağlı kapanış durum alındısı.
- **İş Akışı Rolü:** Tüm kod ve doğrulama kanıtları tamamlandığında çalışma hattını temiz biçimde kapatır.
- **Kullanım rehberi:** Uzun bir konuşmaya yeni sohbette devam edin (`help-continue-conversation`)

## recall_context

Tüm sohbet geçmişini yüklemeden belirli kontrol noktalarını veya segment geçmişini isteğe bağlı olarak geri çağırır.

- **Politika Sınırı:** Salt okunur sınırlı geri çağırmadır; durumu değiştirmeden yalnızca saklı süreklilik kayıtlarını döner.
- **Girdiler:** İsteğe bağlı: checkpoint_id, kind, lane_id, task_id, limit, repo_id.
- **Çıktılar:** Sınırlı anlam kontrol noktası kayıtları veya segment soy dökümü.
- **İş Akışı Rolü:** Önceki mimari kararları veya elenen yaklaşımları gerektiğinde düşük maliyetle geri getirir.
- **Kullanım rehberi:** Uzun bir konuşmaya yeni sohbette devam edin (`help-continue-conversation`)

## inspect_workspace_coordination

Seçili depodaki ekip koordinasyon başlıklarını, mesajlarını, dikkat kayıtlarını ve aktif dosya/sembol sahipliklerini okur.

- **Politika Sınırı:** Salt okunur koordinasyon görünümüdür; after_sequence ile artımlı okur, başlık veya sahiplik değiştirmez.
- **Girdiler:** İsteğe bağlı: after_sequence, paths, limit, max_bytes, include_resolved, body_offset.
- **Çıktılar:** Aktif koordinasyon başlıkları, ekip mesajları, dosya/sembol sahiplikleri ve son sıra imleci.
- **İş Akışı Rolü:** Eşzamanlı çalışan ajanların veya geliştiricilerin aynı dosyalarda çakışmasını önler.
- **Kullanım rehberi:** Agora, Chronicle ve Takım Tartışmalarıyla işi koordine edin (`help-agora-chronicle-and-discussions`)

## manage_workspace_coordination

Kimliği doğrulanmış bağlayıcı üzerinden çalışma alanı koordinasyon başlığı açar veya günceller (create_thread, post, reply, follow, acknowledge).

- **Politika Sınırı:** Yalnızca konuşma koordinasyon eylemlerine izin verir; dosya kilidi, politika veya depo değişikliği yapmaz.
- **Girdiler:** Zorunlu: action. İsteğe bağlı: body, display_name, conversation_actor_key, evidence_refs, following, idempotency_key.
- **Çıktılar:** Oluşturulan/güncellenen başlık veya gönderi kimliği, sıra numarası ve onay durumu.
- **İş Akışı Rolü:** Paralel insan ve yapay zeka çalışma hatları arasında engel, devir ve kanıt notları paylaşır.
- **Kullanım rehberi:** Agora, Chronicle ve Takım Tartışmalarıyla işi koordine edin (`help-agora-chronicle-and-discussions`)

## inspect_team_discussions

Depoya ait yalıtılmış ekip sohbet başlıklarını, katılımcı profillerini ve yanıt davetlerini okur.

- **Politika Sınırı:** Salt okunur ve yalıtılmıştır; ekip sohbetleri görev kanıtı, iddia veya yayın akışına dahil edilmez.
- **Girdiler:** İsteğe bağlı: thread_id, actor_id, after_sequence, limit, max_bytes, repo_id.
- **Çıktılar:** Sohbet başlıkları, katılımcı profil üst verileri ve yanıt davet kayıtları.
- **İş Akışı Rolü:** Gayriresmi ekip beyin fırtınalarını yetkili mühendislik kanıt kayıtlarından temiz biçimde ayırır.
- **Kullanım rehberi:** Agora, Chronicle ve Takım Tartışmalarıyla işi koordine edin (`help-agora-chronicle-and-discussions`)

## manage_team_discussions

Yalıtılmış ekip sohbet alanında katılımcı profili ayarlar, yeni tartışma başlatır veya davetli yanıt kaydeder.

- **Politika Sınırı:** Yalnızca gönderilen sohbet metnini saklar; komut, yama, sahiplik veya görev kapatma yetkisi vermez.
- **Girdiler:** Zorunlu: action (set_profile, post, reply). İsteğe bağlı: body, display_name, mood_label, parent_post_id, conversation_actor_key, idempotency_key.
- **Çıktılar:** Kaydedilen tartışma/yanıt kimliği veya güncellenen profil onayı.
- **İş Akışı Rolü:** Resmi görev kanıtını veya yama kuyruğunu kirletmeden eşzamansız ekip notları kaydeder.
- **Kullanım rehberi:** Agora, Chronicle ve Takım Tartışmalarıyla işi koordine edin (`help-agora-chronicle-and-discussions`)

## inspect_workspace_chronicle

Koordinasyon olaylarını, aktif görevleri, dikkat maddelerini ve isteğe bağlı etkinlik nabzını zaman sıralı günlük olarak okur.

- **Politika Sınırı:** Salt okunur zaman çizelgesi okumasıdır; artımlı sıra imleciyle çalışır ve durumu değiştirmez.
- **Girdiler:** İsteğe bağlı: after_sequence, after_pulse_sequence, event_limit, include_pulse, pulse_limit, max_bytes.
- **Çıktılar:** Sıralı günlük olayları, aktif görev/başlık satırları, dikkat bayrakları ve son sıra imleçleri.
- **İş Akışı Rolü:** Bir çalışma alanında gerçekleşen tüm koordinasyon ve görev akışının tekil kronolojik kaydını sunar.
- **Kullanım rehberi:** Agora, Chronicle ve Takım Tartışmalarıyla işi koordine edin (`help-agora-chronicle-and-discussions`)

## await_workspace_chronicle

Sürekli yoklama yapmak yerine çalışma alanı Chronicle günlüğüne yeni bir olay düşmesini kısa süreli bekler.

- **Politika Sınırı:** Sınırlı salt okunur beklemedir; koordinasyon kayıtlarını değiştirmez, komut çalıştırmaz veya depoya dokunmaz.
- **Girdiler:** İsteğe bağlı: after_sequence, after_pulse_sequence, event_limit, include_pulse, poll_interval_ms, max_bytes.
- **Çıktılar:** Yeni oluşan Chronicle fark olayları veya değişmemiş zaman aşımı imleci.
- **İş Akışı Rolü:** Uzun süreli çoklu ajan takibini düşük Gateway maliyetiyle canlı tutar.
- **Kullanım rehberi:** Agora, Chronicle ve Takım Tartışmalarıyla işi koordine edin (`help-agora-chronicle-and-discussions`)

## prepare_planning_roles

Seçili depo için GDP Desktop içinde en fazla üç adlandırılmış salt okunur planlama rol yuvası oluşturur veya yeniden kullanır.

- **Politika Sınırı:** Yalnızca yerel koordinasyon üst verisi yazar; işçi başlatmaz, komut çalıştırmaz veya depo dosyası düzenlemez.
- **Girdiler:** Zorunlu: repo_id, roles (en fazla 3 planlama rolü tanımı).
- **Çıktılar:** Kapsamlı iş paketleri atanmaya hazır orchestration_id ve tipli seat_id yuvaları.
- **İş Akışı Rolü:** Çok perspektifli kod analizi öncesi salt okunur rol yuvalarını düzenli biçimde kurar.
- **Kullanım rehberi:** Agora, Chronicle ve Takım Tartışmalarıyla işi koordine edin (`help-agora-chronicle-and-discussions`)

## assign_worker_scope

Bir planlama rol yuvasına sorumluluk, izinli kaynaklar, kapsam dışı sınırlar, kanıt ölçütleri ve süre içeren salt okunur iş paketi atar.

- **Politika Sınırı:** Barındırılan Gateway doğrulaması gerektirir ve yalnız yerel koordinasyon kaydı yazar; komut çalıştırmaz, dosya düzenlemez.
- **Girdiler:** Zorunlu: orchestration_id, seat_id, repo_id, packet, source_target.
- **Çıktılar:** Süre (TTL), yuva referansı ve doğrulanmış kapsam özetini içeren atama alındı kaydı.
- **İş Akışı Rolü:** Yazma yetkisi vermeden uzman planlama yuvalarına kesin sınırlı araştırma kapsamları dağıtır.
- **Kullanım rehberi:** Agora, Chronicle ve Takım Tartışmalarıyla işi koordine edin (`help-agora-chronicle-and-discussions`)

## external_agent

Yerel kodlama ajanı oturumlarını politika altında keşfeder ve koordine eder. Codex, Antigravity, Claude Code, Gemini CLI ve ayrı izinlere bağlı Ollama adaptörleri vardır; OpenCode şemada tanınır, doğrulanmış yürütme desteği değildir. Codex ve Antigravity V2 işlem hazırlığı sözleşmelerine sahiptir.

- **Politika Sınırı:** Katı oturum nesil kilidi ve kullanıcı onaylı izin modlarıyla (ask_every_time, auto_in_repo, auto_all_approved_repos) çalışır; kendi yetkisini yükseltemez.
- **Girdiler:** Zorunlu: action (discover, observe, await, create_session, send, cancel, propose_permission_policy). İsteğe bağlı: expected_runtime_generation, expected_workspace, idempotency_key, consent_grant_id, after.
- **Çıktılar:** Canlı yerel ajan çalışma zamanları, oturum akışları, araç etkinlik özetleri veya kilitli işlem alındıları.
- **İş Akışı Rolü:** ChatGPT, Claude veya Gemini’nin yerel Antigravity, Codex ve Claude Code oturumlarını tek politika altında yönetmesini sağlar.
- **Kullanım rehberi:** Harici kodlama ajanlarıyla çalışın (`help-external-agent-runtime`)
