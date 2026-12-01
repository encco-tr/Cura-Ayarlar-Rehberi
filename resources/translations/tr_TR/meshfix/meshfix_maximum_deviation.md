Maksimum Sapma (Maximum Deviation)
====
Cura, yazıcı anakartının boğulmasını önlemek için çok sık ve minik çizgilerden oluşan karmaşık yolları sadeleştirir. Bu ayar, sadeleştirme sırasında yeni çizilen yolun orijinal model eğrisinden en fazla ne kadar uzaklaşabileceğini (sapabileceğini) belirler.

![Çözünürlük düşürülmeden önceki hali](../../../articles/images/meshfix_maximum_resolution_0.05.png)
![Çözünürlük aşırı düşürüldükten sonraki hali](../../../articles/images/meshfix_maximum_resolution_1.png)

Yüksek poligonlu modellerde binlerce minik hareket komutu arka arkaya gelir; yazıcı işlemcisi bunları okuyup yetiştiremeyince kafa anlık duraksamalar yapar ve nozul beklerken yüzeyde pütür veya küçük sivilceler oluşur. Cura [Maksimum Çözünürlük](meshfix_maximum_resolution.md) değerinden kısa çizgileri birleştirir, ama yeni yol orijinalinden bu ayardaki mesafe kadar bile sapacaksa birleştirmeyi yapmaz.

* **Değeri artırırsanız:** G-code çok daha sadeleşir, işlemci rahatlar ve takılma kaynaklı sivilceler azalır. Ancak Cura her katmanı kendi içinde 2 boyutlu sadeleştirdiği için katmanlar arası çizgiler hafifçe farklı yerlerden kırpılır; fazla artırırsanız yüzey pürüzsüzlüğünü kaybedip dalgalı ve düzensiz görünür. Sağlamlık için çizgi genişliğinin yarısından fazla sapmaya izin vermemek gerekir.
* **Değeri çok düşürürseniz:** Orijinal şekle birebir sadık kalınır ama sadeleştirme neredeyse hiç yapılamaz. Özellikle eski anakartlarda veya yüksek hızlı baskılarda yazıcı komutlara yetişemeyip kekeleyebilir ve yüzey kalitesi bozulabilir.
