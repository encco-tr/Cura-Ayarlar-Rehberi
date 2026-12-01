Destek X/Y Mesafesi (Support X/Y Distance)
====
Bu ayar, destek ile modelin yan duvarları arasında yatayda ne kadar boşluk bırakılacağını belirler.

![Destek ile model arasındaki yatay boşluk](../../../articles/images/support_xy_distance.png)

Ayarı değiştirdiğinizde şunlar olur:
* **Mesafeyi artırırsanız:** Destek modelin yan yüzeyine çarpıp yapışmaz, parçanın yanlarında iz kalmaz ve desteği sökmek kolaylaşır. Ancak boşluk büyüdüğü için küçük çıkıntılar desteksiz kalabilir.
* **Mesafeyi azaltırsanız:** Küçük çıkıntılar bile yakından desteklenir, ama destek yan duvarlara fazla yaklaşıp yapışabilir ve parçanın yüzeyinde iz bırakabilir.

X/Y ve Z mesafesi arasındaki denge
----
Hem yatay (X/Y) hem de dikey (Z) boşluğu aynı anda tam tutturmak eğimli yüzeylerde mümkün olmaz; bu yüzden ikisinden birine öncelik vermek gerekir. Bu tercihi [Destek Mesafesi Önceliği](support_xy_overrides_z.md) ayarı belirler:

![X/Y mesafesi Z'ye öncelikli](../../../articles/images/support_xy_overrides_z.svg)

* **X/Y, Z'ye öncelikliyse:** Dikeydeki Z boşluğu gerekenden fazla açılsa bile yataydaki X/Y mesafesi korunur (yine de Z mesafesi minimum sınır olarak korunmaya devam eder).

![Z mesafesi X/Y'ye öncelikli](../../../articles/images/support_z_overrides_xy.svg)

* **Z, X/Y'ye öncelikliyse:** Dikeydeki Z mesafesi tam korunur, gerekirse yataydaki X/Y mesafesi küçültülür. Bu durumda X/Y mesafesi sadece desteğin tepesi dışında kalan yan bölgelerde etkili olur.
