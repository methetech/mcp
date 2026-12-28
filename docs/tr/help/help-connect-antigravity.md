# Antigravity’yi GDP’ye bağlayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/antigravity-gdp-baglantisi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/connect-antigravity-to-gdp/](../../en/help/help-connect-antigravity.md)  
> **MCP `doc_id`:** `help-connect-antigravity` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-28

Bağımsız dağıtılan GDP eklentisini kurun, tarayıcı OAuth ile giriş yapın ve yerel çalışmayı GDP sürekliliğiyle birlikte koruyun.

---

## Bağımsız eklentiyi kurun ve yetkilendirin

Antigravity CLI’da Git Diff Patcher’ı [herkese açık GitHub deposundan](https://github.com/methetech/gdp-agy) kurun.

```bash
agy plugin install https://github.com/methetech/gdp-agy
```

İstendiğinde (veya /plugin ya da /mcp girişinden) Me the Tech hesabınızla tarayıcı OAuth yetkilendirmesini tamamlayın. Barındırılan MCP uç noktası https://mcp.methe.tech/gdp/mcp adresidir; eklenti yerel çalışma arkadaşı kuralını ve altı iş akışı becerisini paketler, statik araç kopyası, gömülü sır veya yerel GDP daemon içermez. GitHub dağıtımı bağımsızdır; Google onayı veya resmî mağaza onayı anlamına gelmez.

## Kullanılabilir çalışma modunu seçin

OAuth ile yetkili demo okuma/inceleme alıştırma alanıdır. Barındırılan Account Mode, cihaz çevrimdışıyken de hesap bağlamını, koordinasyonu, sürekliliği ve düğüm envanterini sunar. Connected Device / Node Mode, yerel depo işlemleri, kontroller ve desteklenen dış yürütme için çalışan yetkili GDP Desktop veya Node gerektirir. Güncel kataloğu keşfedin; her aracın etkin olduğunu varsaymak yerine kesin cihaz ve onaylı projeyi seçin.

## Çalışmayı sürdürün ve sonucu doğrulayın

Olağan yerel düzenleme, arama ve terminal yürütmesini Antigravity’nin kendi akışında tutun. Checkpoint’leri kurtarmak, etkin dosya iddialarını incelemek, bağımsız işleri koordine etmek, yetkili uzak işlemleri yönlendirmek ve kanıt kaydetmek için GDP kullanın. GDP üzerinden yama, kontrol veya yayın gerektiğinde yerel izinlere uyun ve işlem kaydıyla gerçek durumu inceleyin. Eklenti girişi tek başına Git push, terminal yürütmesi, bulut değişikliği veya diğer cihazlara erişim yetkisi vermez.

> **Yüzey:** `cross-surface` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-28
