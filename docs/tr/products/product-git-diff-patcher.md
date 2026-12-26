# Git Diff Patcher (GDP)

> **Canlı Kanonik Sayfa:** https://mcp.methe.tech/tr/gdp  
> **İngilizce Sürüm:** [https://mcp.methe.tech/gdp](../../en/products/product-git-diff-patcher.md)  
> **MCP `doc_id`:** `product-git-diff-patcher` · **Güncelleme:** 2026-12-26

Desteklenen yapay zeka istemcilerini kendi makinenizdeki kod depolarına, araçlara, terminale ve çalışma akışlarına bağlar.

---

**Yapay Zeka Destekli Yerel Çalışma Sistemi** (AKTİF · YEREL ÇALIŞTIRMA)

Desteklenen yapay zeka istemcilerini kendi makinenizdeki kod depolarına, araçlara, terminale ve çalışma akışlarına bağlar.

GDP, desteklenen yapay zeka istemcilerinin kendi makinenizdeki kod depoları, araçlar, terminal ve çalışma akışlarıyla kontrollü biçimde çalışmasını sağlar. GDP Desktop, işi sizin belirlediğiniz yerel kurallara göre yürütür.

## Temel Kabiliyetler

- GDP Desktop’ta yerel çalışma
- GDP ürün kataloğunda 90+ araç
- Patch Doctor ve Doğrulama

## Desteklenen Platformlar ve Yüzeyler

- **Windows (GDP Desktop + Node):** Microsoft Store MSIX veya `winget install 9NFZG9ZRZ1Z0` ile yerel Win32 çalışma alanı, çekirdek kum havuzu (`windows_psec_v1`) ve isteğe bağlı WSL2 aracısı (`gdp wsl-broker`).
- **macOS (Apple Silicon arm64):** Yerel GDP Node arka plan çalışma zamanı + Menü Çubuğu uygulaması + CLI (`curl -fsSL https://methe.tech/gdp/downloads/macos/install.sh | bash`), GDP Web ve macOS Seatbelt yalıtımı ile birlikte.
- **Linux (x86_64):** Yerel GDP Node + Sistem Tepsisi / `systemd --user` + CLI (`curl -fsSL https://methe.tech/gdp/downloads/linux/install.sh | bash` veya `.deb`), GDP Web ve Linux bubblewrap yalıtımı ile birlikte.
- **GDP Web (`https://gdp.methe.tech`):** Her üç işletim sisteminde canlı fark (diff), depo gezgini, canlı terminal kontrolleri, onaylar ve cihaz ayarları için tarayıcı çalışma alanı.

## Planlar ve Fiyatlandırma Yaklaşımı

- **Ücretsiz ($0):** Yerel öncelikli çalışma, aylık 15M Gateway Token, 3 bilgisayara kadar.
- **Ücretli Gateway Planları:** Lite ($2/ay), Plus ($5/ay), Pro ($10/ay) — **%0 yapay zekâ model komisyonu**. Kendi ChatGPT, Claude, Codex, Gemini, Antigravity veya yerel modelinizi kullanın.
- Tüm fiyatlandırma: [mcp.methe.tech/gdp/fiyatlandirma](https://mcp.methe.tech/gdp/fiyatlandirma) · İndir: [mcp.methe.tech/gdp/indir](https://mcp.methe.tech/gdp/indir)
