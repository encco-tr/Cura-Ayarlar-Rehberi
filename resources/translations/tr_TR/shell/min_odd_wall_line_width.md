En Küçük Tek Sayılı Duvar Genişliği (Minimum Odd Wall Line Width)
====
İnce parçalar basarken Cura, duvar çizgilerinin genişliğini modelin tam kalınlığına göre ayarlar ya da daha az duvar sırası kullanmayı seçer. Bu ayar, duvar sayısı tek olduğunda tam ortadaki tek çizginin hangi genişlik sınırının altında tamamen kaldırılacağını belirler. [Ortadaki iki çizginin birleştirilme sınırından](min_even_wall_line_width.md) ayrı olarak ayarlanabilir.

![Ortadaki çizgi çok ince kaldığında yanındaki iki duvar genişletilir](../../../articles/images/min_wall_line_width_0_34.png)
![Bu ayarı düşürünce ortadaki çizgi çok daha ince noktalara kadar basılmaya devam eder](../../../articles/images/min_wall_line_width_odd_0_1.png)

Çift ve Tek Sayılı Duvar Farkı
----
Bu ayar, özellikle duvar sayısı tek olduğunda — yani ortada iki yerine tek bir çizgi varken — bu tek çizginin kaldırılıp yanındaki iki çizginin biraz genişletilmesi kararını yönetir.

Tek ve çift duvar sınırlarının ayrı ayarlanmasının nedeni, geçiş anındaki farktır:
* **Tek sayıdan çift sayıya geçerken:** Ortadaki tek çizgi bir yerde durur ve etrafındaki duvarların birbirine yaklaşmasına yer açar. Yan duvarlar tam birleşene kadar arada ufak bir boşluk kalır.
* **Çift sayıdan tek sayıya geçerken:** Ortadaki iki çizgi birbirine doğru kapanıp birleşir ve uçlarda hafifçe üst üste biner.

Bu ayarı düşürdüğünde tek-çift geçişlerindeki boşluklar küçülür; çift sayılı duvar sınırını düşürdüğünde ise çift-tek geçişlerindeki fazla plastik birikmesi azalır. Tek çizgi kesildiğinde oluşan boşluklar, birleşim yerindeki hafif plastik fazlalığına göre gözle daha çok fark edilir. Bu yüzden bu ayarı [çift sayılı duvar sınırından](min_even_wall_line_width.md) biraz daha düşük tutmak genelde daha iyi sonuç verir.

Bu ayarı **azaltırsan**:
* Ortadaki tek çizgi sona erdiğinde oluşan boşluklar küçülür.
* Ortadaki çift çizgi grubunun çıkabileceği en yüksek genişlik azalır.
* Çizgiler incelir; çok ince çizgilerde filament akışı düzensizleşebilir.
* Daha fazla duvar sırası basılacağı için baskı süresi uzar.

**Bu ayar sadece normal dış duvarlar için değil; ek üst ve alt yüzey duvarları, destek duvarları, iç dolgu duvarları ve iç içe (concentric) desenler için de geçerlidir.**
