Ağaç Destek Dal Çapı (Tree Support Branch Diameter)
====
Bu ayar, ağaç destek dallarının üst kısmındaki kalınlığını belirler. Dalın en uç noktası ince başlar; aşağıya indikçe [Ağaç Destek Dal Çapı Açısı](support_tree_branch_diameter_angle.md) ayarına göre giderek kalınlaşır.

![1.4 mm çaplı dal şekli](../../../articles/images/support_tree_branch_diameter_1_4mm_5.png)
![5 mm çaplı dal şekli](../../../articles/images/support_tree_branch_diameter_5mm.png)

* **Artırırsan:** Dallar çok daha kalın ve sağlam olur; nozul üzerinden geçerken dalı devirme riski azalır. Ancak kalın dallar dar boşluklardan süzülemediği için tabladan ziyade modelin üstüne basmak zorunda kalabilir ve yüzeyde daha fazla iz bırakabilir. Ayrıca kalın dallar birbirine hızlıca kaynayarak birleşir; bu durumda içteki duvar çizgileri kaybolacağı için orta kısımlar desteksiz kalabilir. Bunu önlemek için geniş [dal aralığı](support_tree_branch_distance.md) bırakman veya destek içine biraz [iç dolgu](../support/support_infill_rate.md) eklemen gerekir.
* **Azaltırsan:** İnce dallar modelin etrafından kolayca dolaşıp tablaya iner ve parçada minimum iz bırakır, fakat baskı sırasında kırılma veya devrilme ihtimali artar.
