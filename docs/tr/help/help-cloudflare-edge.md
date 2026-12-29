# Cloudflare DNS, önbellek ve Edge kurallarını denetleyip yönetin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/cloudflare-dns-onbellek-ve-edge-yonetimi/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/manage-cloudflare-dns-cache-and-edge/](../../en/help/help-cloudflare-edge.md)  
> **MCP `doc_id`:** `help-cloudflare-edge` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Zone sağlığını, DNS kayıtlarını (SVCB/HTTPS dahil), önbelleği, WAF’ı, yönlendirmeleri ve Turnstile’ı inceleyin; SHA-256 onaylı edge değişikliklerini önizleyip uygulayın.

---

## DNS veya Edge kurallarını değiştirmeden önce kesin zone’u inceleyin

Çevrimiçi GDP Node üzerinde onaylı Cloudflare Platform bağlantısıyla `inspect_cloudflare_edge` aracını kullanın. `audit_zone_health` öncesinde zone’ları listeleyip kesin `zone_id` kimliğini doğrulayın; DNS kayıtlarını, zone/önbellek ayarlarını, SSL sertifika paketlerini, WAF ve yönlendirme kurallarını, özel sayfaları, Turnstile sitekey’lerini (gizli anahtarları değil), GraphQL analiz özetlerini ve denetim günlüklerini okuyun. OAuth gerektirmeyen Seviye 1–5 yapay zekâ ajan web hazırlık taraması (`audit_agent_readiness`) için özel **Ajan Hazır Web Yüzeylerini Denetleme** rehberine bakın.

## Kesin harici değişikliği önizleyin

`inspect_cloudflare_edge` üzerinden DNS kayıt ekleme/güncelleme/silme (`A`, `AAAA`, `CNAME`, `TXT`, `MX`, `NS`, `SRV`, `CAA` ve RFC 9460 `SVCB` ile `HTTPS` kayıtları dahil), URL/önek önbelleği temizleme, önbellek/zone ayarı, WAF kuralı, yönlendirme kuralı veya Turnstile bileşeni oluşturmayı önizleyin. Yeni bir UUID v4 `request_id` (ve isteğe bağlı `preview_ttl_seconds`, varsayılan `86400` sn / 24 saat) belirtin; kesin zone, kayıt, kural veya URL listesini ve dönen 64 karakterlik SHA-256 özetini inceleyip aynı `request_id` ve `sha256` ile `manage_cloudflare_edge` üzerinden uygulayın. Geri alınabilir alt alan adı DNS kayıtları ve önbellek temizlemeleri etkin **Güvenli Bulut Otopilotu** yetkisiyle değişiklik öncesi anlık görüntü alınarak uygulanabilir; apex (`@`), `MX` ve `NS` DNS değişiklikleri ile yıkıcı silmeler her zaman açık insan onayı gerektirir.

## Doğrulayın ve belirsiz sonucu uzlaştırın

`get_change_receipt` kaydını okuyun; ardından güncel DNS/ayar/kural envanterini ve canlı genel HTTPS yanıtını doğrudan sınayın. Sağlayıcı API kabulü tek başına küresel DNS yayılımını veya temiz CDN önbelleğini garanti etmez; belirsiz sonuçta yıkıcı işlemi tekrarlamak yerine `get_change_receipt` ile durumu uzlaştırın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
