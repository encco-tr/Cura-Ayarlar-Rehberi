İlk Katman Destek Çizgi Aralığı (Initial Layer Support Line Distance)
====
Desteğin doğrudan tablaya değen ilk katmanındaki çizgi sıklığını, desteğin geri kalanından bağımsız olarak ayarlayabilirsin. Bu ayar, tabladaki ilk destek katmanında yan yana duran iki çizgi arasındaki mesafeyi belirler.

![İlk katmandaki destek deseni üst katmanların iki katı sıklıkta basılmış](../../../articles/images/support_initial_layer_line_distance.png)

* **Tablaya yapışmayı güçlendirir:** İlk katmanda mesafeyi düşürüp çizgileri sıklaştırmak, desteğin tablaya temas ettiği alanı büyütür. Böylece destek tablaya iyi yapışır ve üstüne binen katmanlar da sağlam bir zemine tutunur.
* **Maliyeti ve yüzeyi etkilemez:** Sadece ilk katmanı değiştirdiği için desteğin genel sağlamlığını, baskı süresini veya harcanan filamenti neredeyse hiç etkilemez. Yukarıdaki havada kalan eğimlerin (overhang) kalitesini iyileştirmek için ise [Destek Tavan Çizgi Aralığı](support_roof_line_distance.md) ayarını kullanmalısın.
* **Önemli ipucu:** Bu değeri, ana destek gövdesindeki çizgi aralığının tam katı veya tam böleni olacak şekilde ayarlaman iyi olur. Böylece üstteki destek çizgileri tam olarak ilk katmandaki çizgilerin üstüne oturur, boşluğa düşüp havada kalmaz.
