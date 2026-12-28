# Linux üzerinde GDP kurulumu, systemd ve bubblewrap

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/linux-kurulum-systemd-ve-bubblewrap/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/linux-setup-systemd-and-bubblewrap/](../../en/help/help-linux-install-and-systemd.md)  
> **MCP `doc_id`:** `help-linux-install-and-systemd` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

~/.local/opt/gdp kurulumu, sıkılaştırılmış kullanıcı systemd servisi, bubblewrap/Landlock koruması, kullanıcıya özel AF_UNIX soketi ve GDP Web kullanımı için eksiksiz Linux rehberi.

---

## GDP Node kurulumunu yapın ve kullanıcı systemd servisini etkinleştirin

GDP, Linux `x86_64` paketlerini `https://mcp.methe.tech/gdp/indir` adresinde hem `.deb` paketi hem de root yetkisi gerektirmeyen `install.sh` betikli `.tar.gz` arşivi olarak sunar:

1. `.tar.gz` arşivini açın ve `./install.sh` betiğini çalıştırın (veya Debian/Ubuntu sistemlerde `.deb` paketini kurun). `.deb` kurulumu paket yöneticisinin gerektirdiği yönetici yetkilerini isteyebilir; root gerektirmeyen yol arşiv yükleyicisidir.
2. `install.sh`, ikili dosyaları `~/.local/opt/gdp` altına kurar (`GDP_INSTALL_DIR` ile değiştirilebilir), `gdp`, `gdp-node`, `gdp-control` ve `gdp-tray` bağlantılarını `~/.local/bin` içine oluşturur ve `~/.config/systemd/user/gdp-node.service` konumuna `0600` izinli kullanıcı düzeyi bir `systemd` servisi kaydeder.
3. Servis asla root olarak çalışmaz; `NoNewPrivileges=yes`, `PrivateTmp=yes`, `ProtectSystem=full` (`/usr`, `/boot` ve `/etc` salt okunur kalırken `$HOME` altındaki onaylı depolarınıza yama uygulanmasına izin verir) ve `UMask=0077` sınırlarını zorunlu kılar, `Environment=` veya `ExecStart=` içinde hiçbir sır tutmaz.

```bash
./install.sh
systemctl --user status gdp-node.service
gdp status
gdp doctor
```

## bubblewrap çekirdek izolasyonunu açın ve soket güvenliğini doğrulayın

Linux doğrulama komutları, Landlock denetimiyle birlikte çekirdek ad alanı yalıtımı için `bubblewrap` (`bwrap`) kullanır (`gdp.posix-isolation-probe.v1`):

- **Çekirdek izolasyonu için `bubblewrap` kurun:** GDP, `bwrap` ikili dosyasını `--unshare-user --unshare-net --unshare-pid --ro-bind / / --dev /dev --proc /proc -- /bin/true` sınamasıyla koşulsuz doğrular. `bwrap` kurulu değilse veya ayrıcalıksız kullanıcı ad alanları kapalıysa (`/proc/sys/kernel/unprivileged_userns_clone == 0`), katı çekirdek izolasyonu sessizce düşmek yerine çalışmayı reddeder; dağıtımınızın paket yöneticisiyle `bubblewrap` kurun (`sudo apt install bubblewrap` / `sudo dnf install bubblewrap`) veya kısıtlı kapsayıcı ortamlarında bilinçli olarak `native_guarded` profilini seçin.
- **Kullanıcıya özel `AF_UNIX` IPC (sıfır TCP):** Linux’ta `gdp`, önce `$XDG_RUNTIME_DIR/gdp/core.sock` yolunu (kullanılamıyor veya sahiplik kontrolünden geçmiyorsa `~/.local/state/gdp/core.sock` yolunu) kullanır ve her istekten önce sembolik bağlantı olmadığını, `S_ISSOCK` türünü, `0600` iznini ve `getuid()` eşleşmesini doğrular.
- **Kimlik bilgisi saklama:** Bağlı Me the Tech hesap belirteçleri düz metin ortam değişkenleri yerine masaüstü Secret Service anahtar deposunda tutulur.

> Masaüstü oturumu bulunmayan Linux sunucularında SSH çıkışından sonra da `gdp-node.service` servisinin açık kalması için `loginctl enable-linger "$USER"` çalıştırabilir; depo ve yamalarınızı **GDP Web** (`https://gdp.methe.tech`) üzerinden uzaktan yönetebilirsiniz.

## Linux tepsisi, protokol işleyicisi ve güvenli yükseltme adımlarını kullanın

Linux masaüstü ortamlarında (GNOME, KDE Plasma veya Wayland/X11 oturumları):

- **Otomatik başlayan tepsi ve `gdp://` bağlantıları:** `install.sh`, `~/.config/autostart/gdp-tray.desktop` dosyasını kurar ve tarayıcı hesap eşleştirme bağlantılarının `gdp-control --protocol-url` yoluna yönlenmesi için `~/.local/share/applications/gdp-protocol.desktop` dosyasını `xdg-mime` ile `x-scheme-handler/gdp` için kaydeder.
- **GDP Web ile tam çalışma tezgâhı:** Yerel `gdp-node.service` yetkinize bağlı olarak farkları incelemek, gelen yamaları yönetmek, kontrolleri çalıştırmak ve otomasyon frenlerini açıp kapatmak için `https://gdp.methe.tech` adresini kullanın.
- **Veri kaybetmeden yükseltin:** En güncel Linux `.tar.gz` arşivini indirip `./install.sh` betiğini yeniden çalıştırın. Betik `gdp-node.service` ve `gdp-tray` süreçlerini düzenli biçimde durdurur, `~/.local/opt/gdp` içindeki ELF ikili dosyalarını yeniler ve onaylı depolarınız ile politikalarınızı koruyarak servisi yeniden başlatır.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-26
