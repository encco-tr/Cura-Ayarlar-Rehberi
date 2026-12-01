Destek Dolgu Çizgi Yönü (Support Infill Line Direction)
====
Destek çizgilerinin hangi açıyla basılacağını ayarlar. Normalde Cura, desteklenen yüzeyin boşluktan atlama mesafesini en aza indirmek için destek çizgilerini modelin alt çizgilerine dik olacak şekilde yerleştirir.

![0° açı](../../../articles/images/support_infill_angle_0.png)
![30° açı](../../../articles/images/support_infill_angle_30.png)

* **Ne zaman değiştirmeli?** [Üst/Alt Çizgi Yönleri](../top_bottom/skin_angles.md) ayarını değiştirdiyseniz, destek çizgilerinin açısını da modelin alt yüzey çizgilerine dik kalacak şekilde güncellemeniz gerekir.
* **Yanlış açı riski:** Özellikle paralel boşlukların uzun olduğu Lines ve ZigZag [Destek Desenleri](support_pattern.md) kullanırken destek çizgileri model çizgileriyle aynı yöne denk gelirse, modelin alt çizgileri desteklerin arasına düşüp sarkabilir.

<!--if cura_version >= 4.3-->
**Cura 4.3 sürümünde bu ayar kaldırılıp yerine [Destek Çizgi Yönleri (Support Line Directions)](support_infill_angles.md) ayarı getirilmiştir.**
<!--endif-->
