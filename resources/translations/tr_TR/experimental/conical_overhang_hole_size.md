Maksimum Sarkma Delik Alanı (Maximum Overhang Hole Area)
====
[Sarkmaları Basılabilir Hale Getir](conical_overhang_enabled.md) ayarı açık olduğunda, dört bir yanı kapalı ve aşağıya bakan deliklerin içi kademeli olarak dolup tamamen kapanabilir. Bu ayar, belirli bir alanın altındaki kapalı deliklerin doldurulmadan açık kalmasına izin verir.

![Deliğin kapanmaması için tepedeki küçük sarkma alanı açık bırakılmış](../../../articles/images/conical_overhang_hole_size.png)

Dış yüzeylerdeki normal sarkmalar yine aşağıya doğru uzatılarak basılabilir açıda tutulur; sadece dört tarafı kapalı deliklerin en tepesindeki küçük sarkma bölgesi korunur.

* **İdeal değer:** Çoğu model için birkaç on milimetrekare (mm²) civarı değerler oldukça güvenlidir.
* **Değeri çok düşük tutarsanız:** Desteğe hiç ihtiyacı olmayan küçücük sarkmaları bile kapatmak için model gereksiz yere değiştirilir ve delikler dolabilir.
* **Değeri çok yüksek tutarsanız:** Boşluktan atlaması (köprülemesi) zor, büyük sarkma alanları oluşur. Büyük alanlar oluşuyorsa modeli değiştirmek yerine önce [köprüleme ayarlarını düzenlemeye](bridge_settings_enabled.md) göz atmanız daha iyi olur.
