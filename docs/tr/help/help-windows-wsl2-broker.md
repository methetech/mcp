# Windows’ta yetkili WSL2 aracısını kullanın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/windowsta-wsl2-aracisini-kullanmak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/use-wsl2-broker-on-windows/](../../en/help/help-windows-wsl2-broker.md)  
> **MCP `doc_id`:** `help-windows-wsl2-broker` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-26

Windows’ta Wsl/E_ACCESSDENIED (çıkış 4294967295) hatasını gdp wsl-broker ile depo kapsamlı, root olmayan yetkili aracı izni vererek güvenli biçimde çözün.

---

## WSL2 komutları Windows Çekirdek PSEC içinde neden başarısız olur

GDP, doğrulama komutlarını varsayılan **Windows Çekirdek PSEC (AppContainer)** izolasyon kafesi (`windows_psec_v1`) içinde çalıştırdığında Windows, AppContainer süreçlerinin WSL2 COM/ALPC servisine erişmesini bilerek engeller. Bu nedenle doğrudan PSEC içinden `wsl.exe --list --verbose` veya WSL kullanan bir betik çağrıldığında `Wsl/E_ACCESSDENIED` ve `4294967295` çıkış kodu döner.

GDP, tüm deponuzu sessizce PSEC dışına düşürmek yerine isteğe bağlı, ana sistem tarafında yetkilendirilen bir aracı (`host_wsl_broker_v1` / sözleşme `gdp.wsl-broker.v1`) sunar. Böylece sıradan tüm komutlar PSEC çekirdek kafesinde kalırken yalnızca açıkça izinli ve root olmayan WSL2 işlemleri güvenle yönlendirilir.

## Depo kapsamlı WSL2 aracı iznini verin ve yönetin

WSL2 aracı izinleri, PSEC kafesinin çekirdek düzeyinde erişemediği özel yerel durum dosyasında (`wsl-broker-grants-v1.json`) saklanır ve `gdp wsl-broker` komutuyla onaylı depo başına açıkça tanımlanır:

```powershell
# Mevcut aracı izinlerini ve çalışma zamanı durumunu inceleyin
gdp wsl-broker list
gdp wsl-broker status --repo <repo_id_veya_yol>

# Tek bir onaylı depoya root olmayan WSL2 aracı izni verin
gdp wsl-broker grant --repo <repo_id_veya_yol> --distro Ubuntu-24.04 --user devuser --allow-noca --allow-script .tools/noca/verify-lite.ps1

# İhtiyaç bittiğinde izni anında geri alın
gdp wsl-broker revoke --repo <repo_id_veya_yol>
```

- **Durum kökü eşleşmesi:** `gdp wsl-broker` komutunu etkin oturumunuzun kullandığı GDP çalışma zamanıyla (standart Store/Node veya Dev Modu durum kökü) çalıştırdığınızdan ve `gdp wsl-broker status` çıktısında `granted: true` gördüğünüzden emin olun.
- **İzin kapsamı seçenekleri:** Verilen izin varsayılan olarak salt okunur WSL ön kontrollerini (`--status`, `--version`, `--list --verbose`, `--list --quiet`) açar. İzinli NVIDIA NOCA alt komutları için `--allow-noca`, depo içi incelenmiş PowerShell betikleri içinse yinelenebilir `--allow-script <goreli.ps1>` bayrağını ekleyin (betikler yalnızca `-File` ile çalıştırılır; satır içi `-Command` veya `-EncodedCommand` reddedilir).

> `gdp wsl-broker revoke` ile izni kaldırdığınız anda o çalışma alanındaki sonraki WSL komutları tekrar standart koşulsuz engelleyen `windows_psec_v1` davranışına döner.

## Değiştirilemez güvenlik kurallarını ve yönlendirmeyi doğrulayın

Aracı üzerinden geçen her çalıştırma, Hold My Beer açıkken dahi aşılamayan sıkı kurallara tabidir:

- **Sessiz düşürme yok, root yok:** `fortress` izolasyonu ve **Acil Duraklatma** altında koşulsuz reddedilir. Yetki yükseltmez ve `root` ya da `uid 0` kullanımını (`--user root` / `-u root`) doğrulama aşamasında engeller.
- **WSL dağıtımı değiştirilemez:** Yönetimsel dağıtım komutları (`--install`, `--unregister`, `--shutdown`, `--terminate`, `--import`, `--export`, `--mount`) her zaman engellidir.
- **Temizlenmiş ortam ve süreç denetimi:** `WSLENV=""` ayarlanır, ana sistem sırları ve belirteçleri ortamdan tamamen arındırılır, çalıştırma başına yalıtılmış geçici klasör kullanılır ve Windows Job Object (`active_after_teardown=0`), zaman aşımı ile çıktı boyutu sınırları zorunlu tutulur.
- **Güvenli NOCA komut listesi:** Sır okuyan veya yıkıcı NOCA bayrakları ile alt komutları (`credentials read/put/delete/migrate`, `vm destroy`, `gateway destroy`, `sandbox destroy`, `--skip-image-verification`, `--api-key`, `--password-stdin`) kalıcı olarak engellidir.
- **Canlı arka uç doğrulaması:** İzin verdikten sonra İncele Terminali’nden veya `submit_suggested_checks` üzerinden `wsl --list --verbose` çalıştırın; sonuç kaydında arka ucun `host_wsl_broker_v1` ve çıkış kodunun `0` olduğunu doğrulayın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-26
