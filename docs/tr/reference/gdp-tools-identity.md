# GDP Araçları: HESAP VE GERİ BİLDİRİM (2 Araç)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp#tools  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp#tools](../../en/reference/gdp-tools-identity.md)  
> **MCP `doc_id`:** `gdp-tools-identity` · **Koleksiyon:** `reference` · **Güncelleme:** 2026-12-30

HESAP VE GERİ BİLDİRİM grubundaki 2 GDP aracı: get_profile, feedback.

---

GDP Tool Atlas grubu **HESAP VE GERİ BİLDİRİM** kapsamındaki **2 aracın** tam sözleşmesi, politika sınırları, girdileri, çıktıları ve iş akışı rolleri.

## get_profile

Bağlı Me the Tech hesap profilini okur.

- **Politika Sınırı:** Kimliği doğrulanmış okuma; hesabı belirler, işlem yetkisi vermez.
- **Girdiler:** Zorunlu girdi yok.
- **Çıktılar:** Bağlı hesap profili.
- **İş Akışı Rolü:** İşten önce hesabı doğrula.
- **Kullanım rehberi:** GDP hesap kimliğini, yönlendirmeyi ve yetkiyi teşhis edin (`help-mcp-connection-authority`)

## feedback

Desktop çevrimdışıyken bile son geri bildirimleri listeler veya kullanıcının onayladığı hata, özellik, UX ya da genel geri bildirimi iletir.

- **Politika Sınırı:** Gönderim için açık kullanıcı onayı gerekir; gizli bilgiler, token ve yerel yollar gönderilmez.
- **Girdiler:** action: list veya submit; gönderimde category, title ve message.
- **Çıktılar:** Geri bildirim kaydı veya son kayıtların listesi.
- **İş Akışı Rolü:** Somut sorunu kullanıcı incelemesinden sonra bildir.
- **Kullanım rehberi:** GDP’de veri akışı ve paylaşım (`help-data-and-privacy`)
