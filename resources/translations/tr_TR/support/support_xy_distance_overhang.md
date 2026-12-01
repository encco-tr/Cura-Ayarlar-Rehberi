Minimum Destek X/Y Mesafesi (Minimum Support X/Y Distance)
====
Desteğin dikey mesafesi (Z) yatay mesafeye (X/Y) öncelikli seçildiğinde, Cura [Destek Z Mesafesi](support_z_distance.md) değerini koruyabilmek için yatay boşluğu normal [Destek X/Y Mesafesi](support_xy_distance.md) değerinin altına düşürebilir. Bu ayar, Z öncelikli olsa bile yatayda bırakılacak en küçük güvenli boşluğu belirler ve desteği modelin yan duvarına yapışmaktan kurtarır.

![Z mesafesi yüzünden X/Y boşluğu çok daralırsa minimum X/Y mesafesi devreye girer](../../../articles/images/support_z_overrides_xy.svg)

Ayarı değiştirdiğinizde şunlar olur:
* **Değeri artırırsanız:** Desteğin dik ve orta eğimli yüzeylerde modelin yanına çarpıp gereksiz iz bırakma ihtimali azalır ve desteği sökmek kolaylaşır. Ancak bu ayar zaten normalde desteklenmesi gereken orta-dik eğimlerde devreye girdiği için, boşluğu çok artırmak o bölgedeki çıkıntının biraz sarkmasına ve yüzey kalitesinin düşmesine yol açar.
* **Değeri azaltırsanız:** Eğimli yüzeyin altı daha sıkı desteklenir ve sarkma azalır, fakat destek yan duvara çok yaklaşıp yapışabilir.
