Değişken Katman Geçiş Adımı (Adaptive Layers Variation Step Size)
====
İki komşu katman arasında katman kalınlığının bir adımda en fazla ne kadar değişebileceğini belirler. Katman kalınlığı bir anda yarıya düşer veya iki katına çıkarsa nozuldaki filament akışı yetişemez; bu ayar geçişi yumuşatarak akış hatalarını önler.

![Büyük adım değerinde katman kalınlığı bir anda sert şekilde değişir](../../../articles/images/adaptive_layer_height_variation_step_0_05.png)
![Küçük adım değerinde katman kalınlığı yumuşak bir geçişle değişir](../../../articles/images/adaptive_layer_height_enabled.png)

Değeri azaltıp geçişi yumuşattığında şunlar olur:

* **Fazla akış (topaklanma) azalır:** İnce katmana geçerken nozul basıncı yavaşça düşmeye vakit bulur, yüzeyde pütür veya kabarcık kalmaz.
* **Eksik akış (boşluk) azalır:** Kalın katmana geçerken filament akışı kademeli artar, çizgiler zayıf düşmez.
* **Şerit farkı gizlenir:** Farklı katman kalınlıkları ışığı farklı yansıtsa da geçiş geniş bir alana yayıldığı için bant izi göze batmaz.
* **Ani eğimlerde basamak kalabilir:** Modelde birdenbire yatık bir yüzey başladığında kalınlık yeterince hızlı incelemeyeceği için basamak izi tekrar görünebilir.
* **Dik duvara geçişte süre uzayabilir:** Yatık yüzeyden dik duvara sert geçiş olduğunda katmanlar hemen kalınlaşamaz, birkaç katman gereksiz yere ince basılıp vakit kaybettirebilir.

Not: Algoritma gereği bu kademeli geçiş her zaman modeldeki açı değişiminin **üst tarafında** gerçekleşir.
