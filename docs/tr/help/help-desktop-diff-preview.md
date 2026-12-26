# Diff Preview’da değişiklikleri inceleyin ve kopyalayın

> **Canlı Kanonik Sayfa:** https://methe.tech/yardim/gdp/gdp-desktop-diff-preview-kullanmak/  
> **İngilizce Sürüm:** [https://methe.tech/help/gdp/use-gdp-desktop-diff-preview/](../../en/help/help-desktop-diff-preview.md)  
> **MCP `doc_id`:** `help-desktop-diff-preview` · **Koleksiyon:** `help` · **Güncelleme:** 2026-12-25

Diff Preview, Uncommitted Changes veya All Files altındaki seçili satırları izler ve uzun diff’leri kaydırdıkça yükler. Önizleme veya kopyalanan parça, uygulanmış yama ya da Git commit’i değildir.

---

## Diff kapsamını seçin veya All Files görünümüne geçin

Windows GDP Desktop **Inspect** ekranında (ve macOS, Linux ya da uzak inceleme için **[GDP Web](https://gdp.methe.tech)** üzerinde) **Uncommitted Changes** altında bir veya birden fazla satır seçerek diff’lerini odaklayabilir veya **Deselect All (Show All Diffs)** ile tam görünümü geri getirebilirsiniz. Ayrıca **All Files** ağaç görünümüne geçerek değişmemiş temiz kaynak dosyalarını da doğrudan Inspect içinden okuyabilirsiniz.

Çok uzun diff’ler ve büyük kaynak dosyaları aniden kesilmek yerine siz kaydırdıkça parça parça (lazy load) yüklenir; Diff Preview yakınlaştırma düzeyiniz ve satır kaydırma (word wrap) tercihiniz oturumlar arasında korunur. Satır seçimi yalnızca önizlemeyi değiştirir; depo genelindeki bir Git işlemini kendiliğinden daraltmaz.

## Diff bağlamını kopyalayın

**Fark Önizleme (Diff Preview)** üzerine sağ tıklayarak seçili metni kopyalayabilir; **Tüm Farkı Kopyala (Copy Entire Diff)**, **Eklenen Satırları Kopyala (Copy Added Lines +)** veya **Geçerli Değişiklik Bloğunu Kopyala (Copy Current Hunk @@)** seçeneklerini kullanabilirsiniz. **Yama Dosyası Olarak Dışa Aktar (Export as .patch File...)** standart birleşik yama metnini kaydeder. Paylaşmadan önce kopyalanan kapsamı inceleyin; tek bir değişiklik bloğu tek başına geçerli bir yama için yeterli bağlam içermeyebilir.

## İncelenen metni Patch Input’a taşıyın

Görüntülenen metni düzenlemek veya doğrulamak için **Send Diff to Patch Input** seçeneğini kullanın. Hedef depoyu ve oluşan yamanın tamamını doğrulayın, ardından uygulamadan önce **Patch Input** sağ tık menüsünden **Run Patch Doctor (Preflight Check)** çalıştırın.

## Dosya durumunu ve satır işlemlerini inceleyin

Dosya satır menüsü **Open in Default Editor**, **Show in Explorer** (veya **Show Target in Explorer**), **Copy Relative Path** ve **Copy Full Path** işlemlerini sunar. Gelen yama satırında ayrıca **Apply Selected File(s)** bulunur.

Kapsam sınırlarını net tutun: **Unapply to Incoming** geri alma anlık görüntülerinden geçer ve seçili satırlardan daha geniş bir kapsamı etkileyebilir; **Discard Local Changes** da önizleme filtresinden daha geniş çalışma ağacı durumunu değiştirebilir. Bir sonraki adıma geçmeden önce işlem sonucunu okuyup güncel diff’i karşılaştırın.

## Platforma Özgü Notlar (Windows, macOS ve Linux)

### Windows (GDP Desktop + Node)

- GDP Desktop İncele; Kaydedilmemiş Değişiklikler, Tüm Dosyalar kaynak önizlemesi, ihtiyaç anında (lazy) fark yükleme ve `Ctrl+2` Fark Odağı sunar — GDP Web’in birleşik/bölünmüş fark görünümüyle karşılaştırmak için sağa kaydırın.

### macOS (Apple Silicon · Menu Bar + CLI + GDP Web)

- macOS’ta sözdizimi vurgulu birleşik fark, yan yana bölünmüş fark, Tüm Dosyalar gezgini ve `⌘K` hızlı geçişi için GDP Web **İncele** (`gdp.methe.tech/incele`) ekranını kullanın.

### Linux (x86_64 · Tray / systemd + CLI + GDP Web)

- Linux’ta yerel `gdp-node` servisinizle beslenen birleşik/bölünmüş fark inceleme, Tüm Dosyalar gezgini ve `Ctrl+K` hızlı geçişi için GDP Web **İncele** (`gdp.methe.tech/incele`) ekranını kullanın.

> **Yüzey:** `desktop` · **Kategori:** `how-to` · **Kaynak Doğrulama:** 2026-12-07
