# Kaktüs Doktoru — ALAN BİLGİSİ · TİCARET ALTYAPISI

> **Canlı Kanonik Sayfa:** https://methe.tech/referanslar/kaktus-doktoru/  
> **İngilizce Sürüm:** [https://methe.tech/references/cactus-doctor/](../../en/cases/case-kaktus-doktoru.md)  
> **MCP `doc_id`:** `case-kaktus-doktoru` · **Koleksiyon:** `cases` · **Güncelleme:** 2026-12-28

Botanik bilgi ve ticaret mimarisi: yerelleştirilmiş taksonomi, sözlük, katalog, stok ve ödeme akışları.

---

## Yönetici Özeti ve Temel Katmanlar

Botanik taksonomi ve sözlük kayıtları yerelleştirilmiş katalog, varyant ve stok akışlarıyla bağlantılıdır.

- **Sonuç:** Bağlantılı botanik ve katalog verisi ile ticaret akışı kodu.
- **Proje kapsamı:** Botanik Taksonomi · Ürün–Sözlük Bağlantıları · Ticaret Akışı

## Problem

Kaktüs Doktoru botanik bilgi ile perakendeyi bir araya getirir. Proje kapsamı, bağımsız bir içerik kütüphanesi yerine insanların bulup satın alabileceği ürünlerle bağlantılı bir bitki sözlüğü ve hiyerarşik taksonomi gerektirir.

## Mimari

28 Aralık 2026 tarihinde incelenen kaynak kodu taksonomi ve botanik sözlük kayıtlarını, yerelleştirilmiş içeriği, ürün-sözlük bağlantılarını, ürün varyantlarını ve stok yapısını tanımlar. Mağaza, arama ve sözlük verisi bu bağlantılı kavramları kullanır. Ticaret kodunda sipariş için stok ayırma ve PayTR ödeme adaptörü; mağaza veri akışında Google ve Microsoft katalog projeksiyonlarının hazırlanması ve doğrulanması bulunur.

## Kanıt ve sınırlar

Bu anlatım canlı sağlayıcı veya ödeme testi değil, kaynak kodunda bulunan akışları açıklar. Önceki proje anlatımındaki yüksek ürün ve tür adetleri hedef niteliğindeydi; güncel kayıt sayısı, bilimsel doğruluk, üretim senkronizasyonu, ödeme aktivasyonu ve gecikme bu kaynak incelemesiyle kanıtlanmamıştır. Proje bağlantısı bütün akışların canlıda çalıştığının kanıtı değildir.

Proje bağlantısı (çalışma zamanı kanıtı değil): https://kaktusdoktoru.com
