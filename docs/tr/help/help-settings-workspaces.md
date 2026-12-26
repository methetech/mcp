# Çalışma alanları ve yoksayma kuralları ayarları referansı

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ayarlar-calisma-alanlari-ve-yoksayma-kurallari/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/settings-workspaces-and-ignore-rules/](../../en/help/help-settings-workspaces.md)  
> **MCP `doc_id`:** `help-settings-workspaces` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-26

GDP’nin .gitignore, .gdpignore, onay değişmezlerini ve hassas dosya korumasını durum okumaları, yama dışa aktarımları, gelen kuyruklar ve ZIP arşivlerinde nasıl uyguladığını öğrenin.

---

## Zorunlu çalışma alanı güvenlik değişmezlerini inceleyin

**Ayarlar → Çalışma Alanları (Settings → Workspaces)** bölümündeki altı ayar `Local Security Policy · Pinned` olarak işaretlenmiştir; bunlar uzaktan veya bir yapay zekâ istemcisi tarafından devre dışı bırakılamayan temel güvenlik kurallarıdır:

- **`confirm_incoming_apply`** — *Küresel Gelen Yama Onay Kuralı* (`Local Security Policy · Pinned`, varsayılan: `Always On Globally`). Belirli bir depoya **Ayarlar → Otomasyon** altında ayrıca kapsamlı Otomatik Uygulama (Auto-Apply) izni vermediğiniz sürece her gelen yama açık onay gerektirir.
- **`workspace.approval_invariant`** — *Klasör Kaydı Sınırsız Yazma Yetkisi Değildir* (`Local Security Policy · Pinned`, varsayılan: `Enforced`). Bir Git deposunu veya proje klasörünü onaylamak önce salt okunur inceleme izni verir; dosya yazma, yama uygulama ve terminal komutları ayrı onaylara bağlıdır.
- **`patch_respect_gitignore`** — *Dışa aktarılan yama bağlamında `.gitignore` kurallarına uy* (`Local Security Policy · Pinned`, varsayılan: `Enforced (On)`). Değişiklik farkları ve bağlam paketleri toplanırken `.gitignore` içindeki derleme çıktılarını ve bağımlılık klasörlerini hariç tutar.
- **`patch_respect_gdpignore`** — *Dışa aktarılan yama bağlamında `.gdpignore` kurallarına uy* (`Local Security Policy · Pinned`, varsayılan: `Enforced (On)`). Salt okunur inceleme ve yama bağlamı aktarımında depo içi `.gdpignore` kurallarını uygular.
- **`zip_respect_gitignore`** — *ZIP depo anlık görüntülerinde `.gitignore` kurallarına uy* (`Local Security Policy · Pinned`, varsayılan: `Enforced (On)`). Derleme çıktılarını ve `node_modules` gibi klasörleri dışa aktarılan ZIP arşivlerinin dışında bırakır.
- **`zip_respect_gdpignore`** — *ZIP depo anlık görüntülerinde `.gdpignore` kurallarına uy* (`Local Security Policy · Pinned`, varsayılan: `Enforced (On)`). `.gdpignore` ile eşleşen dosyaları ZIP dışa aktarımlarından hariç tutar.

## Durum ve gelen yama yoksayma filtrelerini özelleştirin

**Ayarlar → Çalışma Alanları** altındaki dört anahtar (`Cloud Sync v1`), yoksayılan yolların durum özetlerinde veya gelen yama kuyruğunda görünüp görünmeyeceğini kontrol eder:

- **`status_respect_gitignore`** — *`git status` kontrollerinde `.gitignore` kurallarına uy* (`Cloud Sync v1`, varsayılan: `On`). Salt okunur depo durum özetlerinden `.gitignore` kapsamındaki derleme çıktılarını filtreler.
- **`status_respect_gdpignore`** — *`git status` kontrollerinde `.gdpignore` kurallarına uy* (`Cloud Sync v1`, varsayılan: `On`). Çalışma ağacı değişikliklerini incelerken `.gdpignore` dışlamalarını uygular.
- **`incoming_respect_gitignore`** — *`.gitignore` ile yoksayılan gelen hedefleri gizle* (`Cloud Sync v1`, varsayılan: `Off`). `.gitignore` içindeki yollara yönelik gelen yama öğelerini inceleme kuyruğundan gizlemek isterseniz açın; beklenmedik hedefleri görüp açıkça reddetmek istiyorsanız kapalı bırakın.
- **`incoming_respect_gdpignore`** — *`.gdpignore` ile yoksayılan gelen hedefleri gizle* (`Cloud Sync v1`, varsayılan: `Off`). Yerel `.gdpignore` kurallarıyla eşleşen gelen yama hedeflerini filtreler.

> `incoming_respect_gitignore` ve `incoming_respect_gdpignore` seçeneklerini **Kapalı (Off)** bırakmak, bir yapay zekâ istemcisinin yanlışlıkla derleme çıktısına veya özel bir yola değişiklik önerdiğini anında fark etmenizi sağlar.

## Korunan dosyaları ve yol çiti kurallarını anlayın

Bir depoda etkin Otomatik Uygulama (Auto-Apply) izni veya Hold My Beer açık olsa bile, GDP Node her okuma ve yazma işleminde belirsizlik durumunda duran bir yol çiti (`PathFence`) uygular:

- **Engellenen yol kaçışları:** Mutlak yollar, Windows sürücü/UNC önekleri, `..` üst dizin geçişleri, kontrol karakterleri, `.git` iç dosyaları, sembolik bağlantılar (symlink) ve NTFS birleşim noktaları reddedilir; buna karşılık zararsız Windows Bulut Dosyaları / OneDrive isteğe bağlı yer tutucuları desteklenir.
- **Korunan yazma kontrol dosyaları:** Güvenilmeyen bir yamanın yoksayma kurallarını veya Git kancalarını zayıflatmasını önlemek için `.gdpignore`, `.gitattributes` ve `.gitmodules` dosyalarının otomatik akışlarla değiştirilmesi engellenir.
- **Yerleşik hassas dosya koruması:** `.env`, `.env.*`, `.dev.vars`, `id_rsa`, `id_ed25519`, `credentials.json`, `secrets.json`, `.npmrc`, `.netrc`, `kubeconfig`, `terraform.tfstate` ve özel anahtar uzantıları (`.pem`, `.key`, `.pfx`, `.p12`, `.kdbx`) `path_fence.py` tarafından otomatik olarak yalıtılır.

> **Yüzey:** `desktop` · **Kategori:** `reference` · **Kaynak Doğrulama:** 2026-12-26
