# Kaktüs Doktoru — ALAN BİLGİSİ · TİCARET ALTYAPISI

> **Canlı Kanonik Sayfa:** https://methe.tech/referanslar/kaktus-doktoru/  
> **İngilizce Sürüm:** [https://methe.tech/references/cactus-doctor/](../../en/cases/case-kaktus-doktoru.md)  
> **MCP `doc_id`:** `case-kaktus-doktoru` · **Koleksiyon:** `cases` · **Güncelleme:** 2026-12-26

Kaktüs Doktoru e-ticaret platformu için tasarladığım otonom yapay zeka ve edge-native veritabanı altyapısını inceleyin. 1.800 kaktüs türünün sözlük içeriğini ve 15 basamaklı taksonomiyi kurdum.

---

## Yönetici Özeti ve Temel Katmanlar

Kaktüs Doktoru’nda taksonomi, bakım bilgisi, ürün verisi, teşhis rehberliği, fiyat ve stok bilgisinin birbiriyle tutarlı kalması gerekir. Botanik bilgisini ürün kataloğunun yanında duran içerik olarak değil, operasyonel veri olarak ele alıyorum.

- **Sonuç:** Tür bilgisiyle bağlantılı ürün verisi, teşhis rehberliği ve seçilmiş stok yapısı.
- **Temel Yetenekler:** Botanik Bilgi Grafiği · Yapay Zeka Destekli Teşhis Akışı · Entegre Ticaret
## Problem

Kaktüs Doktoru, yaklaşık 1.800 kaktüs türünü kapsayan ansiklopedik bir bitki sözlüğünün ve 15 seviyeli kapsamlı bir botanik taksonomi ağacının oluşturulmasını gerektiriyordu. Bu ölçekteki bilimsel içeriklerin, tür bilgilerinin ve bakım yönergelerinin manuel olarak hazırlanması ve güncel tutulması, yıllar sürebilecek ciddi bir operasyonel yük oluşturuyordu.

Platformun aynı zamanda 80’den fazla başlangıç ürününü içeren e-ticaret koleksiyonlarını sözlük yapısından bağımsız olarak yönetmesi; Cloudflare Edge üzerinde düşük gecikmeyle çalışması ve PayTR, Google Merchant Center ile Brevo entegrasyonlarını tek bir mimari altında birleştirmesi gerekiyordu.

## Operasyon

Platformun temel mimarisini Astro SSR, Cloudflare D1 ve Drizzle ORM üzerine kurdum. Bu altyapıyı, Vertex AI üzerinden Gemini 3.5 Flash ile çalışan otonom bir içerik zenginleştirme hattıyla birleştirdim.

Geliştirdiğim çok işçili Python otomasyonları sayesinde veritabanındaki yaklaşık 1.801 kaktüs türüne ait ansiklopedik içerikler, bakım yönergeleri ve yapılandırılmış tür verileri otomatik olarak üretildi ve zenginleştirildi. Sözlük girdilerini bilimsel olarak sınıflandırmak amacıyla 15 seviyeli botanik taksonomi mimarisi oluşturuldu.

Ticari ürün kataloğunu ansiklopedik sözlükten ayrı bir veri ve yönetim katmanı olarak tasarladım. Başlangıçtaki 80’den fazla ürünün katalog yönetimi; sepet sistemi, PayTR ödeme altyapısı ve Google Merchant API entegrasyonu ile otomatikleştirildi. Böylece bilimsel içerik operasyonları ile satış operasyonları birbirinden bağımsız şekilde ölçeklenebilir hale getirildi.

## Sonuç

Kaktüs Doktoru bugün, içerik zenginleştirmeden ürün ve satış yönetimine kadar operasyonlarının %85’inden fazlası otomasyonla yürütülen, edge-native bir e-ticaret ve botanik bilgi platformudur.

Yaklaşık 1.800 kaktüs türüne ait sözlük içeriği ve 15 seviyeli taksonomi ağacı, geliştirilen yapay zekâ ve veri işleme hattı sayesinde minimum manuel müdahaleyle yayına hazır hale getirildi. 80’den fazla başlangıç ürüne sahip e-ticaret koleksiyonları ile ansiklopedik botanik kütüphanesi, birbirinden bağımsız ancak aynı platform içerisinde uyumlu çalışan iki ölçeklenebilir katman olarak yapılandırıldı.

Canlı proje: https://kaktusdoktoru.com
