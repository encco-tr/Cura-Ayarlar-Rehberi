İç Dolgu Çizgi Aralığı (Infill Line Distance)
====
İç dolguyu [İç Dolgu Yoğunluğu](infill_sparse_density.md) üzerinden yüzdeyle ayarlamak yerine, yan yana duran dolgu çizgileri arasındaki boşluğu milimetre cinsinden doğrudan girmenizi sağlar. Çizgiler arası mesafe arttıkça genel dolgu yoğunluğu düşer.

Bu ayarı bilmek özellikle üst yüzey kalitesi için çok pratiktir; çünkü çizgi aralığı, en üstteki yüzey katmanının bir dolgu çizgisinden diğerine geçerken kaç milimetrelik boşluktan atlayacağını gösterir. Mesafeyi küçülttüğünüzde üst yüzeyin köprüleme yapacağı aralık kısalır ve çok daha düzgün bir tavan elde edersiniz.

![Çizgiler arası 4 mm mesafe ile %20 dolgu yoğunluğu](../../../articles/images/infill_pattern_grid.png)
![Çizgiler arası 8 mm mesafe ile %10 dolgu yoğunluğu](../../../articles/images/infill_sparse_density_low.png)

Normalde bu mesafe seçtiğiniz dolgu deseni, çizgi genişliği ve yoğunluk yüzdesine göre otomatik hesaplanır; ancak buradaki değer her zaman önceliklidir.

Çizgi aralığını düşürmek (dolguyu sıkılaştırmak) baskıyı şu şekillerde etkiler:
* Parça çok daha sağlam ve darbelere dayanıklı olur.
* Üst yüzey alttan daha iyi desteklendiği için pürüzsüz ve sızdırmaz çıkar.
* İçerideki hava boşlukları küçüldüğünden üst yüzeyde kabarma / çökme izi (pillowing) azalır.
* Daha fazla filament harcanır ve parça ağırlaşır.
* Baskı süresi uzar.
