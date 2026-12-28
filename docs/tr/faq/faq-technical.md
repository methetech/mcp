# SSS: Teknik Detaylar

> **Canlı Kanonik Sayfa:** https://methe.tech/sss/#technical  
> **İngilizce Sürüm:** [https://methe.tech/faq/#technical](../../en/faq/faq-technical.md)  
> **MCP `doc_id`:** `faq-technical` · **Koleksiyon:** `faq` · **Güncelleme:** 2026-12-28

11 yanıtlanmış soru: Teknik Detaylar.

---

## Hangi yapay zeka modellerini kullanıyorsun?

Sağlayıcıdan bağımsız (provider-neutral) bir mimari tercih ediyor; modeli iş yükü, kalite gereksinimi, gizlilik, gecikme, maliyet, lisans ve entegrasyon yüzeyine göre seçiyorum. Ürün veya projeye göre OpenAI, Anthropic, Google ya da uygun açık modeller; desteklendiği yerde kendi API anahtarınız (BYOK) veya yerel çalıştırma kullanılabilir.

## Tek bir model veya cloud sağlayıcısına bağlı mısınız?

Hayır. Uygun olan her yerde taşınabilir arayüzleri ve sağlayıcıdan bağımsız kontrol katmanlarını tercih ediyorum. Cloudflare mevcut edge ve hosted GDP altyapısında önemli bir rol oynuyor; model çıkarımı (inference) veya daha ağır hesaplama işleri ise teknik veriler daha iyi bir seçenek gösterdiğinde farklı sağlayıcılarda, yerel makinelerde, özel altyapıda veya adanmış hesaplama havuzlarında çalışabilir.

## Kendi verilerimizle özel bir model eğitebilir misin?

Evet. Kullanım senaryosuna göre RAG, ince ayar (fine-tuning), gömme (embeddings), erişim hatları veya yerel/özel inference kullanılabilir. Kesin veri akışı seçilen sağlayıcı ve dağıtım modeline bağlı olduğundan; veri paylaşımı, saklama süresi, alt işleyenler ve izolasyon sınırları genel bir vaat yerine her uygulama için açıkça belgelenir.

## Ajan (Agent) sistemleri nedir ve projelerde nasıl kullanılıyor?

Ajan sistemleri planlama, araç kullanma, uzman alt bileşenleri koordine etme ve tanımlı hatalardan toparlanma yeteneklerine sahip olabilir. Otonomiyi açık yetki, risk, gözlemlenebilirlik ve kanıt sınırlarıyla tasarlıyorum; insan incelemesinin seviyesi her işi körlemesine otomatikleştirmek yerine ilgili eyleme ve dağıtım politikasına göre belirlenir.

## Projeler hangi altyapı üzerinde çalışıyor?

Altyapı iş yüküne göre seçilir. GDP, yürütme yetkisi açısından local-first mimaridedir ve barındırılan edge kontrol katmanı işlevlerinde Cloudflare kullanır. Diğer iş yükleri gecikme, maliyet, veri yerelliği veya operasyonel gereksinimler gerektirdiğinde yerel makinelerde, özel altyapıda, AWS, Azure, Google Cloud veya farklı bir hesaplama sağlayıcısında çalışabilir.

## Açık kaynak mı yoksa ticari çözümler mi tercih ediyorsunuz?

Açık kaynak ve ticari bileşenleri lisans, gizlilik, performans, taşınabilirlik ve uzun vadeli maliyete göre değerlendiriyorum. Kaynak kodu erişimi, self-hosting hakkı, mülkiyet ve üçüncü taraf lisans yükümlülükleri her ürün, repo ve sözleşme için baştan açıkça tanımlanır.

## Verilerim nerede saklanıyor ve güvenlik nasıl sağlanıyor?

Güvenlik kontrolleri ürüne ve dağıtım mimarisine göre şekillenir. Veri minimizasyonu, şifreli aktarım, açık erişim sınırları, kısa ömürlü kimlik bilgileri, kapsamlı yetki yürütme ve uygun olduğunda yerel/özel kurulum seçeneklerini tercih ediyorum. Mevzuat uyumu ve sağlayıcı veri kullanım şartları her kurulum, sözleşme ve yargı alanı için ayrı değerlendirilir; genel geçer tek bir garanti olarak sunulmaz.

## Projeyi teslim aldıktan sonra kendim yönetebilir miyim?

Dijital bağımsızlık temel bir tasarım hedefidir. Uygun ürünlerde standart arayüzleri, veri dışa aktarılabilirliğini, yerel kontrolü ve kendi sunucunuzda barındırma (self-hosted) seçeneklerini tercih ediyorum. Kaynak erişimi, yönetim hakları, dokümantasyon, barındırma ve destek şartları ilgili ürün veya proje sözleşmesinde açıkça tanımlanır.

## Web geliştirme projelerinde hangi teknolojileri kullanıyorsunuz?

Etkileşimli web uygulamalarında React 19 ve TypeScript kullanıyor; React Server Components (RSC), React Compiler otomatik optimizasyonları, useOptimistic ve useFormStatus gibi modern hook'lar, React Router v7 ve Vite ile yüksek performanslı arayüzler geliştiriyorum. İçerik, dokümantasyon ve çok dilli kurumsal sitelerde ise Cloudflare Workers ve Pages üzerinde statik-öncelikli Astro mimarisini tercih ediyorum. Core Web Vitals, erişilebilirlik ve düşük gecikmeli edge dağıtımı tüm projelerde varsayılan standarttır.

## Neden React 19 ve modern frontend teknolojilerini tercih ediyorsunuz?

React 19, zengin durum yönetimine sahip etkileşimli uygulamalar için en olgun ve kurumsal düzeyde desteklenen frontend kütüphanelerinden biridir. React Server Components istemciye giden JavaScript yükünü azaltır, React Compiler manuel memoization (useMemo, useCallback) yükünü ortadan kaldırır, TypeScript sözleşme hatalarını erkenden yakalar ve Concurrent Rendering karmaşık arayüzleri akıcı tutar. Zengin istemci etkileşimi gerektiğinde performans ile uzun vadeli bakım kolaylığı arasında sağlam bir denge sunar.

## Ne zaman tam React SPA yerine Astro ve Cloudflare edge mimarisi kullanıyorsunuz?

Kamusal web siteleri, ürün sayfaları, dokümantasyon, blog ve çok dilli içerik yüzeylerinde—bizzat methe.tech dahil—varsayılan olarak sıfır JavaScript gönderen statik-öncelikli Astro mimarisini Cloudflare Workers ve Pages üzerinde self-hosted fontlar ve temiz edge önbellekleme ile kullanıyorum. Gereksiz megabaytlarca istemci kodu göndermeden saniye altı açılış, sıfıra yakın düzen kayması (CLS) ve tertemiz SEO HTML'i elde edilirken, yalnızca gerçek durum yönetimi gerektiren alanlarda React veya adanmış uygulama yüzeyi devreye girer.
