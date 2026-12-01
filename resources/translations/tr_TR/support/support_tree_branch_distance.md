Ağaç Destek Dal Aralığı (Tree Support Branch Distance)
====
Bu ayar, ağaç destek dallarının baskı tablasına değdiği yerdeki iki komşu dal arasındaki mesafeyi belirler.

![1,4 mm aralıkla yerleştirilmiş dallar](../../../articles/images/support_tree_branch_distance_1_4.png)
![5 mm aralıkla yerleştirilmiş dallar](../../../articles/images/support_tree_branch_distance_5.png)

Ağaç destek, havada kalan kısımları tutmak için modelin altına kaydırmalı bir ızgara düzeninde temas noktaları koyar; bu ayar da o ızgaranın sıklığını belirler. Üst ve alt yüzey çizgilerinin yönü nedeniyle, plastiğin iki dal arasında boşluktan atlaması (köprüleme) gereken mesafe genelde bu ayardan biraz daha uzun olur.

Ayarı değiştirdiğinizde şunlar olur:
* **Aralığı azaltırsanız:** Üstteki katmanların iki dal arasında uzun köprüleme yapmasına gerek kalmaz, böylece havada kalan eğimlerin alt yüzeyi daha pürüzsüz çıkar. Ayrıca desteğin üst kısmı daha sıkı ve sağlam olur.
* **Aralığı azaltmanın bedeli:** Daha fazla dal basılacağı için filament tüketimi ve baskı süresi artar.
* **Çok düşürmeyin:** Bu mesafeyi [dal çapının](support_tree_branch_diameter.md) altına indirirseniz dallar tam oluşamadan birbirine kaynar; bu durumda geniş sarkma alanlarının ortası yeterince desteklenmeyebilir.
