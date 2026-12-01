Maksimum Çözünürlük (Maximum Resolution)
====
Çok yüksek detaylı (poligonu bol) modeller her zaman daha iyi baskı vermez; aksine yazıcının işlemcisi minik çizgileri okurken boğulabilir. Bu ayar, Cura'nın dilimleme sırasında çizgileri sadeleştirirken bırakacağı en küçük çizgi uzunluğunu belirler.

![Çözünürlük düşürülmeden önceki hali](../../../articles/images/meshfix_maximum_resolution_0.05.png)
![Çözünürlük aşırı düşürüldükten sonraki hali](../../../articles/images/meshfix_maximum_resolution_1.png)

Yazıcı kafası birbirine çok yakın minik segmentlerden geçerken anakart yeni komutları yetiştiremezse kafa anlık yavaşlar veya duraksar; o sırada nozuldan plastik sızdığı için yüzey pütürlü ve sivilceli çıkar. Yeni yol, orijinal çizgiden [Maksimum Sapma](meshfix_maximum_deviation.md)<!--if cura_version>5.0--> ve alan olarak [Maksimum Akış Alanı Sapması](meshfix_maximum_extrusion_area_deviation.md)<!--endif--> sınırını aşmadığı sürece bu değerin altındaki kısa parçalar tek çizgide birleştirilir.

* **Değeri artırırsanız (çözünürlüğü düşürürseniz):** Gereksiz minik noktalar temizlenir, yazıcı takılmadan akıcı basar ve yüzeydeki duraksama sivilceleri kaybolur. Ancak sadeleştirme her katmanda 2 boyutlu yapıldığı için aşırı artırırsanız duvarlar katman katman tam üst üste binmez ve yüzey yine düzensiz görünür.
* **Değeri çok düşürürseniz:** Modeldeki en ufak kıvrım bile korunur ama G-code içinde binlerce minik hareket birikir. Anakart hızla gelen komutlara yetişemeyince baskı kafası kekeler ve yüzey bozulur.
