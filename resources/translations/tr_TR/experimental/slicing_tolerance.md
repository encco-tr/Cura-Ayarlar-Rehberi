Dilimleme Toleransı (Slicing Tolerance)
====
3D bir modeli belirli kalınlıktaki katmanlara bölerken eğimli yüzeylerde kaçınılmaz olarak ufak basamaklaşma ve ölçü farkları oluşur. Bu ayar, katmanların modelin dış yüzeyini ne kadar sıkı takip edeceğini; yüzeyin içinde mi kalacağını yoksa dışına mı taşacağını belirler.

Orta (Middle)
----
![Orta](../../../articles/images/slicing_tolerance_middle.svg)

Katmanlar orijinal yüzeye olabildiğince yakın kalır. Eğimli yerlerde katman kenarı bazen modelin biraz dışına taşar, bazen de biraz içine girer; sonuç olarak toplam hacim orijinal modele çok yakın olur. Cura bunu, her katmanın tam orta yüksekliğinden kesit alarak hesaplar.

Kapsayıcı (Inclusive)
----
![Kapsayıcı](../../../articles/images/slicing_tolerance_inclusive.svg)

Katmanlar orijinal modelin hacmini *en azından* tamamen içine alır; eğimli yüzeylerde katmanlar dışarı doğru hafifçe taşar. Cura, her katmanın hem alt hem üst sınırından kesit alır ve ikisinden *herhangi birinde* bulunan alanları katmana dahil eder (bir katman yüksekliğinden küçük detaylar yine de atlanır). Toplam parça hacmi genelde orijinalden biraz büyük çıkar.

Dışlayıcı (Exclusive)
----
![Dışlayıcı](../../../articles/images/slicing_tolerance_exclusive.svg)

Katmanlar tamamen orijinal modelin sınırları içinde kalır; eğimli yüzeylerde katmanlar modelin biraz gerisinde (içeride) basılır. Cura, her katmanın hem alt hem üst sınırından kesit alır ve yalnızca *her ikisinde birden* bulunan alanları katmana dahil eder. Toplam parça hacmi orijinal modelden biraz daha küçük çıkar.

Kullanım Amacı
----
Birbiri içine geçecek veya kayarak çalışacak iki parça basıyorsanız, katman taşmaları parçaların sıkışmasına neden olabilir. Bu durumda ayarı **Dışlayıcı (Exclusive)** yapmak, katmanların orijinal ölçülerin dışına taşmasını engeller (çekme, sarkma veya kalibrasyon hataları hariç). Günlük pratikte bu ayar, özellikle eğimli iki yüzey arasındaki geçme boşluğunu (toleransı) biraz açmak veya daraltmak için kullanılır.
