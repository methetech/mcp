# Seviye 1-5 yapay zekâ ajan web hazırlığını ve DNS-AID keşfini denetleyin

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/ajan-hazir-web-yuzeylerini-denetleme/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/audit-agent-ready-web-surfaces/](../../en/help/help-agent-ready-web-surfaces.md)  
> **MCP `doc_id`:** `help-agent-ready-web-surfaces` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-30

Genel HTTPS adreslerinde OAuth gerektirmeyen audit_agent_readiness taramaları çalıştırın; Content-Signal, Link, Markdown müzakeresi, well-known keşfi ve RFC 9460 SVCB DNS-AID kayıtlarını yapılandırıp canlı edge yanıtlarını doğrulayın.

---

## OAuth gerektirmeyen Seviye 1-5 ajan hazırlık denetimi çalıştırın

En fazla **beş** genel HTTPS adresini (`target_urls`) Seviye 1–5 yapay zekâ ajan web hazırlığı kontrollerinden (`scan_profile`: `all`, `content` veya `apiApp`) geçirmek için `inspect_cloudflare_edge(operation="audit_agent_readiness")` çağırın. Bu barındırılan hızlı yol **Cloudflare OAuth bağlantısı gerektirmez**, **sıfır D1 yazımı** yapar ve her adres için yapılandırılmış geçer/uyarı/hata çıktısıyla somut düzeltme önerileri döner:

- **Tarama ve Aktarım (`L1–L2`)**: `Content-Signal` (`ai-train`, `search`, `ai-input`) içeren `robots.txt`, `sitemap.xml`, RFC 8288 `Link` yanıt başlıkları ve `Vary: Accept` ile `x-markdown-tokens` taşıyan `Accept: text/markdown` müzakeresi.
- **Makine Keşfi (`L3–L4`)**: `/.well-known/search?q=…`, `/.well-known/ai-catalog.json` (ARD), `/.well-known/api-catalog` (RFC 9727), `/.well-known/agent-card.json` (A2A), `/.well-known/agent-skills/index.json`, `/.well-known/poppy.json`, `auth.md`, RFC 9728 OAuth Korumalı Kaynak Üst Verisi (alt sayfalar için path-inserted PRM dahil) ve SEP-2127 MCP Server Card uç noktaları.
- **Yerel Ajan Protokolleri (`L5`)**: RFC 9460 DNS-AID `SVCB` kayıtları (`_mcp._agents.<host>`, `_a2a._agents.<host>`), WebMCP tarayıcı araç kaydı (`navigator.modelContext`) ve yalnızca gerçekten destekleniyorsa ticaret keşfi (sahte bildirim üretilmez).

## DNS-AID SVCB/HTTPS kayıtlarını ve edge keşif başlıklarını yayınlayın

Denetim Cloudflare üzerindeki bir zone’da eksik DNS-AID kaydı gösterirse `inspect_cloudflare_edge(operation="preview_dns_record_upsert")` ile kesin RFC 9460 `SVCB` veya `HTTPS` kaydını (`svc_priority`, `svc_target`, `svc_params`) önizleyin ve eşleşen `request_id` + SHA-256 ile `manage_cloudflare_edge(operation="apply_dns_record_upsert")` üzerinden uygulayın (uygun alt alan adları etkin **Güvenli Bulut Otopilotu** yetkisiyle de uygulanabilir). Statik, Worker ve Pages yüzeylerinde taşınabilir uygulama rehberi için `https://feed.methe.tech/skills/agent-ready-web-surface` veya `https://mcp.methe.tech/` üzerinden MIT Feed `agent-ready-web-surface` becerisini yükleyebilirsiniz.

## Canlı edge yanıtlarını doğrulayın ve eski olumsuz önbellekleri temizleyin

Başarılı bir Pages veya Worker dağıtımı, her edge düğümünün yeni keşif dosyasını anında sunacağını garanti etmez; yeni eklenen `/webmcp.js` veya `/.well-known/*` dosyaları önceki bir denemeden kalmış önbellekli `404` yanıtı arkasında takılı kalabilir. Etkilenen kesin URL’leri `preview_cache_purge` / `apply_cache_purge` ile temizleyin, ardından alt sayfalar dahil canlı genel adreslerde `audit_agent_readiness` taramasını yeniden çalıştırarak hem HTTP `200` hem de doğru `Content-Type` / `Vary` başlıklarını doğrulayın.

> **Yüzey:** `cloud` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-30
