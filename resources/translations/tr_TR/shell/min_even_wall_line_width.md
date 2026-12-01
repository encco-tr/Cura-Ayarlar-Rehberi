En Küçük Çift Sayılı Duvar Genişliği (Minimum Even Wall Line Width)
====
İnce parçalar basarken Cura, duvar çizgilerinin genişliğini modelin tam ölçüsüne sığacak şekilde ayarlar ya da gerekirse daha az duvar sırası kullanır. Bu ayar, yan yana duran iki orta duvar çizgisinin hangi genişlik sınırında tek çizgiye düşürüleceğini belirler. [Ortadaki tek çizginin kaldırılma sınırından](min_odd_wall_line_width.md) ayrı olarak ayarlanabilir.

![Ortadaki çizgi parçaya sığacak şekilde genişletilmiş](../../../articles/images/min_wall_line_width_0_34.png)
![Bu ayarı düşürünce Cura tek çizgi yerine iki ince çizgi basıyor](../../../articles/images/min_wall_line_width_even_0_1.png)

Çift ve Tek Sayılı Duvar Farkı
----
Bu ayar, özellikle duvar sayısı çift olduğunda — yani ortada tek bir çizgi yerine iki çizgi varken — o iki çizginin ne zaman birleşip tek çizgiye dönüşeceğini kontrol eder.

Çift ve tek duvar sınırlarının farklı tutulmasının sebebi, çizgilerin geçiş noktasındaki davranışlarıdır:
* **Çift sayıdan tek sayıya geçerken:** Ortadaki iki çizgi uçlara doğru birbirine yaklaşır ve hafifçe üst üste biner. Bu bölgede biraz fazla plastik birikmesi olur.
* **Tek sayıdan çift sayıya geçerken:** Ortadaki tek çizgi bir noktada kesilir ve iki yan duvarın arası hemen kapanmadığı için parçada ufak bir boşluk kalabilir.

Bu yüzden bu ayarı düşürürsen çift-tek geçişlerindeki fazla plastik birikmesi azalır; tek sayılı duvar sınırını düşürürsen de tek-çift geçişlerindeki boşluklar küçülür. Tek çizgi bittiğinde kalan boşluklar, birleşim yerindeki hafif plastik fazlalığından daha çok göze batar. Bu nedenle bu değeri [tek sayılı duvar sınırından](min_odd_wall_line_width.md) biraz daha yüksek tutmak genelde daha temiz sonuç verir.

Bu ayarı **azaltırsan**:
* İki çizginin birleşip tek çizgiye düştüğü yerde üst üste binme (fazla akış) alanı azalır.
* Ortadaki tek çizginin ulaşabileceği en yüksek genişlik düşer.
* Çizgiler incelir; nozul çok ince çizgilerde düzgün filament akışı veremeyebilir.
* Daha fazla duvar sırası basılacağı için baskı süresi uzar.

**Bu ayar sadece normal dış duvarlar için değil; ek üst ve alt yüzey duvarları, destek duvarları, iç dolgu duvarları ve iç içe (concentric) desenler için de geçerlidir.**
