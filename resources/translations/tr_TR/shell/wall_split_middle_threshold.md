Orta Çizgiyi Bölme Eşiği (Split Middle Line Threshold)
====
İnce parçalar basılırken modelin genişliği arttıkça, Cura ortadaki tek duvar sırasını ikiye bölüp duvar sayısını artırır. Bu ayar, tek çizginin hangi genişlik eşiğinde iki ayrı çizgiye bölüneceğini belirler ve [yeni bir orta çizgi ekleme eşiğinden](wall_add_middle_threshold.md) ayrı olarak ayarlanır.

Aslında [Minimum Çift Duvar Çizgi Genişliği](min_even_wall_line_width.md) ayarıyla aynı işi yapar, sadece birimi farklıdır: Burada eşik değeri, çizgi genişliğinin kesri (oranı) olarak girilir. Bölünme sonrası genişlik iki çizgiye paylaştırıldığı için, çift duvarlarda kullanılan değer tek duvar kaldırmaya göre pratikte daha küçük kalır.

![Ortadaki tek çizgi boşluğa sığması için genişletilmiş](../../../articles/images/min_wall_line_width_0_34.png)
![Değer düşürülünce tek çizgi yerine iki çizgi kullanılmış](../../../articles/images/min_wall_line_width_even_0_1.png)

Çift ve Tek Sayıda Duvar Farkı
----
İki çizgi birleşip teke düşerken uçları birbirine yaklaşır ve hafifçe üst üste biner; bu da o noktada çok az fazla plastik birikmesine neden olur. Tek çizgiden çifte geçerken ise ortadaki çizgi aniden biter ve arada ufak bir boşluk kalır. Baskıda boşluklar fazla plastikten daha çok göze battığı için, bu bölme eşiğini yeni orta çizgi ekleme eşiğinden biraz daha yüksek tutmak genelde daha temiz sonuç verir.

Bu ayarı **düşürdüğünüzde** şunlar değişir:
* İki çizginin birleştiği noktadaki üst üste binme ve fazla plastik azalır.
* Ortadaki tek çizginin aşırı kalınlaşmasının önüne geçilir.
* Daha ince çizgiler oluşur; akışı tutturmak zorlaşabilir ve baskı bozulma riski artar.
* Duvar sayısı daha çabuk arttığı için baskı süresi uzar.

**Bu ayar yalnızca dış duvarlar için değil; ek üst/alt yüzey duvarları, destek duvarları, iç dolgu duvarları ve eş merkezli (concentric) desenler için de geçerlidir.**
