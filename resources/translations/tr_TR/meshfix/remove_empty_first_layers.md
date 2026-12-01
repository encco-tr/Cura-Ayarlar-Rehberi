Boş İlk Katmanları Silme (Remove Empty First Layers)
====
Modelin en altında içi boş kalan katmanları siler ve baskıyı tablaya değene kadar aşağı indirir. Böylece nozulun havaya plastik basıp baskıyı bozmasını engeller.

* **Ne zaman işe yarar?** Cura'da modelleri otomatik tablaya oturtma açık olsa bile, tabanı tam düz olmayan veya ilk katmanı basılamayacak kadar küçük kalan parçalarda ilk katman boş çıkabilir. Bu ayar boş katmanları temizleyip parçayı tablaya tam oturtur.
* **İlk katman ayarları korunur:** En alttaki boş katman silinse bile [İlk Katman Baskı Sıcaklığı](../material/material_print_temperature_layer_0.md) gibi ilk katmana özel tüm ayarlar yeni oluşan ilk katmana sorunsuz uygulanır.
* **Ne zaman kapatılır?** Normal baskılarda hep açık bırakmalısın. Sadece çok aşamalı bir baskıda parçayı bilerek havadan başlatman gerekiyorsa kapatabilirsin.
* **Destek ve tolerans etkisi:** Eğer [destek açıksa](../support/support_enable.md) destek tablaya kadar ineceği için ilk katmanlar boş sayılmaz ve parça aşağı kaydırılmaz. Ayrıca [Dilimleme Toleransı](../experimental/slicing_tolerance.md) "Exclusive" (Dar) seçiliyken ilk katman hep boş çıkar; o durumda bu ayar kapalı olursa baskın büyük ihtimalle tutmaz.
