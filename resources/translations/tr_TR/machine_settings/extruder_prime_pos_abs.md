Nozulu Hazırlama Konumunu Sabitle (Absolute Extruder Prime Position)
====
Baskı öncesi [nozulu hazırlama noktası (prime blob)](../platform_adhesion/prime_blob_enable.md) kullanıyorsanız, bu işlemin yapılacağı yeri [X](../platform_adhesion/extruder_prime_pos_x.md) ve [Y](../platform_adhesion/extruder_prime_pos_y.md) ayarlarıyla seçebilirsiniz. Bu ayar ise verilen koordinatların baskı tablası üzerinde sabit bir nokta mı, yoksa nozulun o anki konumuna göre göreceli bir nokta mı olacağını seçer.

* **Açık olduğunda (Sabit konum):** X ve Y değerleri baskı tablasındaki kesin bir noktayı gösterir. Nozul, başlangıç akışını yapmak için her zaman tabladaki o sabit noktaya gider.
* **Kapalı olduğunda (Göreceli konum):** X ve Y değerleri, ilgili ekstrüdere ilk kez geçildiğinde nozulun o an bulunduğu yere eklenir. İlk ekstrüder için referans `[0,0]` noktasıdır; diğer ekstrüderler içinse yazıcı tanım dosyasındaki başlangıç konumları baz alınır.

Bu ayarı kesinlikle **açık** tutmanız önerilir. Sabit konum kullandığınızda o noktaya model yerleştiremeyeceğiniz için nozulun başka bir parçaya çarpma riski olmaz. Göreceli konum ise tablanın herhangi bir yerine denk gelebilir ve yazıcı nozulu temizlerken ilk katmanın tam ortasına plastik bırakabilir. Biraz boşta gezinme süresinden tasarruf sağlar ama baskıyı riske atmaya değmez.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
