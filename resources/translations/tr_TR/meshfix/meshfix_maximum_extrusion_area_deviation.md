Maksimum Akış Alanı Sapması (Maximum Extrusion Area Deviation)
====
İnce bir boşluğa doğru giderek daralan veya genişleyen çizgilerde, Cura tek bir çizginin kalınlığını G-code içinde anlık değiştiremediği için o çizgiyi farklı genişliklerde küçük parçalara böler. Bu ayar, o kademelerin ne kadar sık ve hassas bölüneceğini kontrol eder.

![Yüksek sapmaya izin verildiğinde daha sade ama basamaklı geçiş](../../../articles/images/meshfix_maximum_extrusion_area_deviation_high.png)
![Düşük sapma istendiğinde önizlemede çok kademeli pürüzsüz geçiş](../../../articles/images/meshfix_maximum_extrusion_area_deviation_low.png)

* **Değeri düşürürseniz:** Katman önizlemesinde çizgi genişliği çok yumuşak ve estetik görünür, fakat ortaya devasa sayıda minik G-code satırı çıkar. Pratikte hiçbir yazıcı filament akışını o kadar milimetrik hızda değiştirip fark yaratamaz; aksine anakart komutlara yetişemeyip takılabilir (buffer underrun).
* **Değeri yüksek tutarsanız:** Gereksiz komut kalabalığı önlenir, yazıcı akıcı şekilde basar ve gerçek baskı kalitesinde bir kayıp yaşanmaz. Normal şartlarda bu ayarın işlemciyi zorlamayacak kadar yüksek bırakılması tavsiye edilir.
