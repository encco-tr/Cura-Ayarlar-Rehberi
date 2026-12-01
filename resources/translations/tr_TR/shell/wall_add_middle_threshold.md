Ortaya Çizgi Ekleme Eşiği (Add Middle Line Threshold)
====
İnce parçalar basarken Cura, duvar çizgilerinin genişliğini modele sığacak şekilde otomatik ayarlar veya daha az duvar sırası kullanır. Bu ayar, model biraz kalınlaştığında tam ortaya yeni bir tek çizginin hangi eşikte ekleneceğini belirler; ortadaki iki çizginin [birleşme eşiğinden](wall_split_middle_threshold.md) ayrı olarak ayarlanabilir.

Aslında [En Küçük Tek Duvar Genişliği (Minimum Odd Wall Line Width)](min_odd_wall_line_width.md) ayarıyla aynı mantıktadır, sadece birim olarak normal çizgi genişliğinin oranını (katını) kullanır.

![Ortadaki çizgi çok inceldiğinde yanındaki iki çizgi genişletilir](../../../articles/images/min_wall_line_width_0_34.png)
![Bu eşik düşürüldüğünde ortadaki çizgi çok daha inceyken bile basılmaya başlar](../../../articles/images/min_wall_line_width_odd_0_1.png)

Tek ve Çift Sayıda Duvar Geçişi
----
Bu ayar özellikle duvar sayısının tek sayıya (yani ortada iki yerine tek bir çizginin olduğu duruma) geçtiği noktayı kontrol eder.

Çift sayıdan tek sayıya geçerken ortadaki iki çizgi biraz açılıp yeni çizgiye yer açana kadar arada ufak bir boşluk kalabilir. Tek sayıdan çift sayıya geçerken ise tek çizgi ikiye bölünür ve bir süre üst üste binerek hafif fazla akış oluşturur. Ortaya Çizgi Ekleme Eşiğini düşürmek, boşluk oluşumunu azaltır; bölünme eşiğini düşürmek ise fazla akışı azaltır. Boşluklar baskıda fazlalıktan daha çok göze battığı için bu değeri bölünme eşiğinden biraz daha düşük tutmak genelde daha iyi sonuç verir.

Bu ayarı **azalttığınızda**:
* Ortadaki tek çizginin başlayıp bittiği yerlerde oluşan boşluklar küçülür.
* Yan yana duran iki orta çizginin ulaşabileceği en yüksek genişlik azalır.
* Çok ince çizgiler oluşur; nozul bu kadar ince akışı düzgün basmakta zorlanabilir.
* Çizgiler daha uzun mesafeye yayıldığı için baskı süresi uzar.

**Bu ayar yalnızca normal duvarları değil; ekstra üst ve alt yüzey duvarlarını, destek duvarlarını, iç dolgu duvarlarını ve eş merkezli desenleri de etkiler.**
