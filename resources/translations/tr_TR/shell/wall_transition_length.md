Duvar Geçiş Uzunluğu (Wall Transition Length)
====
Kalınlığı yer yer değişen ince parçalarda duvar sayısı artıp azalırken, Cura'nın bir duvar sırasını eklediği veya çıkardığı bir geçiş bölgesi oluşur. Bu ayar, o geçiş bölgesinin ne kadar uzun bir mesafeye yayılacağını belirler.

![Çok kısa bir geçiş](../../../articles/images/wall_transition_length_0_2.png)
![Daha uzun bir geçiş](../../../articles/images/wall_transition_length_1_5.png)

Geçiş bölgesi ne kadar kısa veya uzun olursa baskıda farklı etkiler görülür:
* **Geçişi kısaltırsanız:** Ortadaki çizgi bittiğinde kalan boşluk veya iki duvar birleşirken oluşan fazla plastik birikmesi (ölçü bozukluğu) en aza iner; alt ve üst yüzeylerde iğne deliği gibi boşluklar kalmaz. Ancak nozul boşluğu hızlıca kapatmak için çok sert dönüşler yapar ve özellikle dış duvarlarda titreşim izi (ringing/gölgelenme) artar.
* **Geçişi uzatırsanız:** Nozulun ivmelenmesi yumuşar (özellikle [köşe dönüş sertliği (Jerk)](../speed/jerk_print.md) sınırının altında kalırsa) ve titreşim izleri azalır. Buna karşılık birleşme noktalarındaki minik boşluklar veya hafif taşmalar biraz daha belirginleşebilir.
* **İdeal başlangıç:** Çizgi genişliğinin 1 veya 2 katı iyi bir başlangıç noktasıdır. Gövdesi esnek veya baskı kafası ağır yazıcılarda değeri biraz yükseltmek, sağlam ve titreşimsiz hızlı yazıcılarda ise daha temiz görüntü için düşürmek işe yarar.

**Bu ayar yalnızca dış duvarlar için değil; ek üst/alt yüzey duvarları, destek duvarları, iç dolgu duvarları ve eş merkezli (concentric) desenler için de geçerlidir.**
