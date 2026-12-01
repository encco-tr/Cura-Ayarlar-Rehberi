Fazla Filament Akışı / Aşırı Akış (Overextrusion)
====
Aşırı akış, yazıcının bir noktaya gerekenden fazla plastik basması durumudur. Fazla gelen malzeme yanlara veya yukarı doğru taşarak yüzeyi pürüzlü ve bozuk hale getirir; ayrıca [ipliklenme (stringing)](stringing.md) ve bolca [topaklanma/damla izi (blobs)](blobs.md) oluşturur.

![Bu baskıda ciddi bir fazla filament akışı sorunu yaşanmış](../../../articles/images/overextrusion.jpg)

Sıcaklık Kontrolü (Temperature control)
----
Fazla filament akışının en yaygın nedeni gereğinden yüksek sıcaklıkta baskı almaktır. [Baskı sıcaklığı](../material/material_print_temperature.md) çok yüksek olursa filament fazla akışkanlaşır ve nozuldan kontrolsüzce akar. Bunun sonucunda genellikle dış duvarlar gibi bölgelerde fazla akış görülürken, iç dolgu gibi yerlerde tam tersine eksik akış oluşabilir.

* Bunu düzeltmek için baskı sıcaklığını kademeli olarak düşürün.
* Kullandığınız filamentin teknik bilgi etiketine bakıp önerilen sıcaklık aralığını kontrol edin ve sıcaklığı bu aralığın alt sınırına doğru çekin.

Filament Çapı (Filament diameter)
----
Piyasada farklı standartlarda filament çapları vardır; en yaygınları 1.75 mm ve 2.85 mm olsa da 3.00 mm de hala kullanılmaktadır. Üstelik her üretici filamenti baştan sona aynı çapta üretemez. Elinizdeki filament Cura'nın beklediğinden daha kalınsa, yazıcı belirli bir uzunlukta filament ittiğinde nozuldan beklenenden daha fazla hacimde plastik çıkar.

* Sorunu çözmek için kumpas kullanarak filamentin gerçek çapını ölçün; kalınlık değişebileceği için birkaç farklı noktadan ve çevresinden farklı açılarla ölçüm alıp ortalamasını çıkarın.
* Bulduğunuz ortalama değeri Cura'daki Malzeme Yönetimi (Material Management) sayfasından malzeme özelliklerine girin.
* Hazır (yerleşik) bir malzeme profili olduğu için çapı düzenleyemiyorsanız, önce profili kopyalayıp (Duplicate) yeni bir kopya oluşturun; ardından çapı değiştirebilirsiniz.

Ekstrüder Kalibrasyonu (Extruder calibration)
----
Bazen sorun doğrudan donanımın, yazıcı yazılımındaki (firmware) ayarlarla uyuşmamasından kaynaklanır. 3D yazıcılarda yaygın olan step motorlu ekstrüderlerde, yazılımın motorun kaç adımda (steps/mm) kaç milimetre filament iteceğini doğru bilmesi gerekir. Bu değer yanlış ayarlanmışsa besleyici filamenti olması gerekenden hızlı veya yavaş iter.

* En doğrusu bu adımı doğrudan yazıcı yazılımından (E-steps kalibrasyonu ile) düzeltmektir.
* Yazılıma müdahale edemiyorsanız, Cura'daki [akış hızını (Flow)](../material/material_flow.md) değiştirerek durumu dengeleyebilirsiniz. Bu durumda tüm [geri çekme mesafelerini](../travel/retraction_amount.md) ve [geri çekme hızlarını](../travel/retraction_speed.md) da aynı oranda güncellemeniz gerekir.

<!--if cura_version<5.0:
Üst Üste Binen Duvarlar (Overlapping walls)
----
Cura normalde baskının dış hatlarını belirlenen çizgi genişliğinde çizer. Parçanın bazı yerlerinde duvarlar birbirine çok yaklaşırsa çizgiler üst üste biner. Bu bölgelere iki kata kadar fazla malzeme basıldığı için duvar kalınlaşır ve damla şeklinde topaklanmalar oluşur. Çakışmanın çok olduğu yerlerde ikinci çizginin akışı engellenir, nozul içindeki basınç artar ve sonunda plastik bir anda dışarı fırlayıp topak bırakır.

* Bunu önlemek için [üst üste binen duvarları dengeleme](../shell/travel_compensate_overlapping_walls_enabled.md) ayarını açabilirsiniz. İkinci çizginin akışı azaltılır ve sadece duvardaki kalan boşluğu dolduracak kadar plastik basılır.
* Duvarlar [Dış Duvar İçe Çekme (Outer Wall Inset)](../shell/wall_0_inset.md) yüzünden çakışıyorsa bu değeri düşürmeyi deneyin.
* Ayrıca [önce dış duvarı basma](../shell/outer_inset_first.md) seçeneğini de kullanabilirsiniz; böylece fazla gelen plastik modelin görünmeyen iç kısmına doğru itilir.-->

Akış Hızını Doğrudan Ayarlama (Directly adjusting flow rate)
----
Fazla akışın nedeni yukarıdakilerden hiçbiri değilse veya kaynağı belli değilse, Cura'daki [akış hızı (Flow)](../material/material_flow.md) ayarını doğrudan düşürebilirsiniz. Yüzey tekrar pürüzsüz görünene kadar akış yüzdesini azaltmak, bilinmeyen etkenleri doğrudan telafi etmenizi sağlar.
