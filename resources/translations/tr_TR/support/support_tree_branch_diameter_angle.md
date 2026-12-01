Ağaç Destek Dal Genişleme Açısı (Tree Support Branch Diameter Angle)
====
Ağaç desteğin dalları ne kadar uzarsa uzasın devrilmesin diye tabana doğru indikçe kalınlaşır. Bu ayar, dalların aşağı doğru hangi açıyla genişleyeceğini kontrol eder.

![5° genişleme açısına sahip bir dalın şekli](../../../articles/images/support_tree_branch_diameter_1_4mm_5.png)
![10° genişleme açısına sahip bir dalın şekli](../../../articles/images/support_tree_branch_diameter_angle_10.png)

Açıyı artırdıkça özellikle uzun parçalarda ağacın alt kısmı daha kalın olur ve şu etkiler ortaya çıkar:
* **Daha sağlam durur:** Taban genişlediği için desteğin baskı sırasında devrilme ihtimali azalır.
* **Süre ve filament artar:** Kalınlaşan gövde daha fazla malzeme ve baskı süresi harcar.
* **Çok yüksek değerlerde dal zayıflayabilir:** Bu açı, dalların çıkabileceği maksimum [dal açısına](support_tree_angle.md) eklendiği için aşırı yüksek değerler bazı durumlarda ağacı daha dayanıksız hale getirebilir.
* **Parçanın üstüne basabilir:** Kalın dallar modelin etrafından dolaşmakta zorlanır ve tabladan ulaşamadığı havada kalan eğimlere modelin kendi üzerinden destek atmak zorunda kalır; bu da parçada iz bırakır.
* **Dilimleme uzar:** Cura'nın dalları modele çarptırmadan hesaplaması zorlaşır ve dilimleme süresi uzar. Bunu hızlandırmak için [Ağaç Destek Çarpışma Çözünürlüğü](support_tree_collision_resolution.md) değerini artırabilirsiniz, ancak o zaman da desteğin sağlamlığı biraz düşer.

İdeal olan, ağacın hiçbir yükseklikte sallanıp devrilmeyeceği kadar geniş ama etrafı da gereksiz doldurmayacak bir açı seçmektir.
