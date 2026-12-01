Yatay Çekme Telafisi Ölçekleme Oranı (Horizontal Scaling Factor Shrinkage Compensation)
====
Parça oda sıcaklığına soğurken oluşan yatay büzülmeyi telafi etmek için modeli dilimlemeden önce sadece X ve Y eksenlerinde otomatik olarak ölçekler. Böylece parça soğuduktan sonra en ve boy ölçüleri tasarımındaki orijinal boyutlara daha yakın kalır.

* **Neden yatay eksen daha kritiktir:** Baskı çizgileri yatay düzlemde serildiği için iç gerilimler en çok X ve Y yönünde oluşur ve parça dikeyden çok yatayda çeker.
* **Sahne ve yerleşim:** Tüm sahne merkezden ölçeklenir; birden fazla modeli yakın dizsen bile hepsi aynı merkezden ölçeklendiği için üst üste binmezler. Çarpışma sınırları da ölçeklendiğinden temizleme kulesi ya da tabla mandallarıyla çakışma yaşamazsın.
* **Değer seçimi ve çizgi etkisi:** `%100` değişiklik yapmaz. ABS veya polipropilen (PP) gibi malzemelerde `%100`'ün biraz üzeri uygundur; `%100`'ün altı ise soğurken genleşen (köpük gibi) malzemeler içindir. Plastik, çizgi boyunca gerilerek basıldığı için o eksende daha fazla çeker; bu yüzden salt katalog değerine değil gerçek baskı yönüne göre ayar vermek daha doğru sonuç verir.
