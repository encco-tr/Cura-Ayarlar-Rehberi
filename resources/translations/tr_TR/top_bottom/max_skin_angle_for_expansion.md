Yüzey Genişletme İçin Maksimum Açı (Maximum Skin Angle for Expansion)
====
Modelin yan duvarları boyunca da üst ve alt yüzey katmanları oluşur; ama bunların hepsini içe doğru genişletmek gereksizdir. Bu ayar, yatayla yaptığı açı belirlediğin değerden daha küçük (yani daha yatay/düz) olan yüzeylerin genişletilmesini sağlar. Böylece üzerindeki çıkıntılı kısımların altı sağlamlaşır, modelin geri kalanında boşuna zaman ve filament harcanmamış olur.

![90 derece seçildiğinde tüm yüzey alanları genişletilir](../../../articles/images/max_skin_angle_for_expansion_90.png)
![45 derece seçildiğinde yalnızca düz ve yataya yakın alanlar genişletilir](../../../articles/images/max_skin_angle_for_expansion_45.png)

* **Ne işe yarar?** Düz üst ve alt yüzeylerin yan dış duvarlara tutunmasını güçlendirir.
* **Açı değerleri:** `0°` tam yataydır; `0°` yaparsan hiçbir yüzey genişletilmez. `90°` ise tam dikeydir; yani modeldeki tüm yüzeyler genişletilir ve baskı süresi ile filament sarfiyatı artar. Genelde `45°` gibi bir değer, sadece gerçekten ihtiyaç duyulan düz alanları güçlendirmek için yeterlidir.
