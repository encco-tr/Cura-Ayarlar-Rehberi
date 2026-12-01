İç Dolgu Çizgilerini Birleştir (Connect Infill Lines)
====
Bu ayar, iç dolgu çizgilerinin iç duvarla veya üst/alt yüzeyle buluştuğu uç noktaları kenar boyunca uzanan bir çizgiyle birbirine bağlar. Böylece kopuk çizgiler yerine neredeyse tek parça, kesintisiz bir iç dolgu hattı oluşur.

![Birleştirilmemiş iç dolgu çizgileri](../../../articles/images/infill_pattern_grid.png)
![Birleştirilmiş iç dolgu çizgileri](../../../articles/images/zig_zaggify_infill_enabled.png)

Bu sayede tüm iç dolgu deseni tek bir çizgiye ya da çok az sayıda uzun çizgiye dönüşür. Her geometride tek çizgiye indirmek mümkün olmayabilir; ayrıca kesit şekli katmandan katmana değişiyorsa çizginin başlangıç noktası katmanlar arasında yer değiştirebilir.

Bu ayarı açtığınızda baskıda şu değişiklikler olur:
* **Parça sağlamlaşır:** İç kenar boyunca fazladan yarım duvar sırası kadar destek eklendiği için parça çok daha dayanıklı hale gelir.
* **Duvarlara daha iyi tutunur:** İç dolgu ile duvarlar arasındaki temas yüzeyi genişlediği için katmanlar ve duvarlar birbirini daha sıkı tutar.
* **Akış daha dengeli olur:** Nozul sürekli plastik basmaya devam ettiği için filament akışı sabit kalır. Özellikle basması zor filamentlerde hızı artırsanız bile akış bozulmaz.
* **Geri çekme azalır:** İç dolgu sırasında geri çekme (ipliklenmeyi önleme) sayısı ciddi oranda düşer; bu da besleme dişlisinin filamenti aşındırmasını önler.
* **Bindirme etkisi artar:** İç dolgunun çok daha büyük bir kısmı duvarlara yaslandığı için [İç Dolgu Bindirme Payı (Infill Overlap)](infill_overlap.md) ayarının etkisi güçlenir.
* **Daha fazla malzeme gider:** Bağlantı çizgileri ekstra filament harcar.
* **Baskı süresi biraz uzayabilir:** Nozulun boşta gezme hareketleri genelde plastik basmaktan hızlı olduğu için kesintisiz çizgiler süreyi hafifçe artırabilir.
* **Dıştan iz belli olabilir:** İç dolgu duvarlara daha fazla bastırıldığı için dış duvar yüzeyinde iç dolgunun izi daha belirgin görünebilir.
