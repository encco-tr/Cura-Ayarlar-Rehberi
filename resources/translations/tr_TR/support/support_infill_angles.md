Destek Dolgu Çizgi Yönleri (Support Infill Line Directions)
====
Bu ayar, modelin altını tutan destek çizgilerinin hangi açıyla basılacağını belirler. Normalde destek çizgileri, taşıdığı yüzey çizgilerine dik gelecek şekilde otomatik ayarlanır ki plastik havada kalıp sarkmasın; istersen bu açıyı buradan kendin değiştirebilirsin.

![0° açıyla basılmış destek çizgileri](../../../articles/images/support_infill_angle_0.png)
![30° açıyla basılmış destek çizgileri](../../../articles/images/support_infill_angle_30.png)
![30° ve 60° arasında dönüşümlü giden destek çizgileri](../../../articles/images/support_infill_angles.png)

* **Birden fazla açı girme:** Virgülle ayırarak birden fazla açı yazabilirsin (örneğin `30, 60`). Bu durumda Cura her katmanda bu açıları sırayla değiştirerek basar.
* **Alt yüzey yönüyle uyum:** Eğer [Üst ve Alt Yüzey Çizgi Yönleri](../top_bottom/skin_angles.md) ayarını değiştirdiysen, destek açısını da buna göre ayarlaman iyi olur. Destek çizgileri modelin alt yüzey çizgilerine dik basılmalıdır; yoksa modelin ilk katman çizgileri destek çizgilerinin arasına düşüp sarkar.
* **Desen seçimine dikkat:** Bu durum özellikle Çizgiler (Lines) ve Zikzak (Zig Zag) [Destek Desenleri](support_pattern.md) kullanırken çok önemlidir; çünkü bu desenlerde çizgiler arasında uzun boşluklar vardır.
