Destek Mesafesi Önceliği (Support Distance Priority)
====
Eğimli bir yüzeyin altında hem yatay [X/Y mesafesinin](support_xy_distance.md) hem de dikey [Z mesafesinin](support_z_distance.md) aynı anda birebir tutması matematiksel olarak mümkün değildir. Bu ayar, ikisi çakıştığında hangisinin öncelikli olacağını seçmenizi sağlar.

X/Y, Z'ye öncelikli (X/Y overrides Z)
----
![X/Y mesafesi Z'ye öncelikli](../../../articles/images/support_xy_overrides_z.svg)

Yataydaki X/Y mesafesi her zaman sabit tutulur; bunun için dikey Z boşluğunun hedeflenenden biraz daha açılması gerekse bile Cura X/Y boşluğunu korur. Yine de Z mesafesi minimum sınır olarak dikkate alınır; yani yüzey çok yataysa Z mesafesi devreye girer ve bu kez X/Y boşluğu biraz büyüyebilir.

Z, X/Y'ye öncelikli (Z overrides X/Y)
----
![Z mesafesi X/Y'ye öncelikli](../../../articles/images/support_z_overrides_xy.svg)

Dikeydeki Z mesafesi her zaman sabit tutulur, gerekirse yataydaki X/Y mesafesi küçültülür. Böylece destek eğimin altını tam gereken mesafeden tutar; X/Y ayarı ise daha çok desteğin tepesi dışındaki yan kenarlarda etkili olur.

Çok dik eğimlerde Z mesafesini korumaya çalışırken yatay boşluk sıfırlanıp destek modelin yan duvarına kaynayabilir; bunu önlemek için [Minimum Destek X/Y Mesafesi](support_xy_distance_overhang.md) ayarı devreye girer.
