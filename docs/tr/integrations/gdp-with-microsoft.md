# GDP ile Microsoft — GitHub, Azure Virtual Machines ve WSL2

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/gdp/ile/microsoft  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp/with/microsoft](../../en/integrations/gdp-with-microsoft.md)  
> **MCP `doc_id`:** `gdp-with-microsoft` · **Koleksiyon:** `integrations` · **Güncelleme:** 2026-12-26

GDP ile seçili değişiklikleri GitHub’a yayımlayın, izinli Azure VM’lerini inceleyin ve kapsamı belirlenmiş WSL2 kontrollerini çalıştırın.

---

İncelenen değişiklikleri GitHub’a yayımlayın, izinli Azure VM’lerini inceleyin ve Windows’ta yetkili WSL2 kontrollerini çalıştırın.

GDP üzerinden GitHub yayını, Azure VM işlemleri ve WSL2 doğrulaması.

## Bağlantı Modları

- Yerel Git kimlik bilgileri
- Kayıtlı Azure hedefleri
- Depo kapsamlı WSL2

## GDP ile Microsoft ürünlerinde yapabilecekleriniz

### Seçili Git değişikliklerini yayımlayın

Diff’i ve testleri inceleyin, GitHub’a yayımlanacak dosyaları seçin ve uzak commit’i doğrulayın.

### Azure VM işlemini planlayın

Yetkili hedefi inceleyin, planı gözden geçirin ve onaylı işlemin sonucunu doğrulayın.

### WSL2 kontrolü çalıştırın

İzinli kontrolü deponun WSL2 aracı izniyle çalıştırın ve sonuçtan yürütme arka ucunu doğrulayın.

## Ürün ve Araç Sayfaları

- **GitHub** (`gdp-with-microsoft-github`): Tam dosya yollarını gözden geçirin, seçili Git değişikliklerini yayımlayın ve uzak commit’i doğrulayın. — https://mcp.methe.tech/gdp/ile/microsoft/github
- **Azure Virtual Machines** (`gdp-with-microsoft-azure-vms`): Yetkili VM hedeflerini inceleyin ve onaylı işlemleri doğrulayın. — https://mcp.methe.tech/gdp/ile/microsoft/azure-vms
- **WSL2** (`gdp-with-microsoft-wsl2`): Windows’ta GDP’nin onayladığı depoda izinli WSL2 kontrollerini çalıştırın. — https://mcp.methe.tech/gdp/ile/microsoft/wsl2

> GDP, Me the Tech tarafından geliştirilen bağımsız bir üründür. Microsoft ve GitHub ilgili sahiplerinin ticari markalarıdır.

## Sıkça Sorulan Sorular

GDP ile kullanabileceğiniz Microsoft ürünleri.

### Hangi Microsoft ürünlerini GDP üzerinden kullanabilirim?

İncelenen değişiklikleri yayımlamak için GitHub’ı, yetkili hedef işlemleri için Azure Virtual Machines’i, Windows GDP cihazında kapsamı belirlenmiş kontroller için WSL2’yi kullanabilirsiniz.

### Azure VM işlemlerine kim yetki verir?

Belirli planı yürütmeden önce bir kullanıcı onaylamalıdır. Azure bağlantısının da hedefte işlem yetkisi olmalıdır.

### WSL2 izni tüm depoları kapsar mı?

İzin belirli bir onaylı depoya, dağıtıma ve root olmayan kullanıcıya bağlıdır.

### Push işlemini hangi izinler kontrol eder?

GDP, deponun yerel yayın politikasını kontrol eder. GitHub ise yerel Git kimlik bilgilerinin hedef uzak depoya ve dala yazma yetkisini denetler.

### Yayını nasıl doğrularım?

GDP yayın kaydını okuyun ve kayıttaki doğrulanmış uzak HEAD’i hedef commit ile karşılaştırın.
