Ağaç Destek Çarpışma Çözünürlüğü (Tree Support Collision Resolution)
====
Ağaç desteğin en büyük eksisi dilimleme süresini uzatmasıdır; çünkü Cura dalların modele çarpmadan dolaşabilmesi için her dal kalınlığına göre ayrı ayrı 3 boyutlu kaçınma alanları hesaplar. Bu ayar, o hesaplamaların ne kadar hassas yapılacağını belirler.

![Düşük çözünürlük (0,2 mm) dalların basamaklı ve pürüzlü görünmesine yol açar](../../../articles/images/support_tree_collision_resolution_lo.png)
![Yüksek çözünürlük (0,02 mm) pürüzsüz dallar oluşturur](../../../articles/images/support_tree_collision_resolution_hi.png)

Cura, özellikle yüksek modellerde ve büyük [Ağaç Destek Dal Genişleme Açısı](support_tree_branch_diameter_angle.md) değerlerinde hesaplamayı hızlandırmak için dal çaplarını bu ayarın katlarına yuvarlar. Bu yüzden dallar yukarı çıkarken bir kalınlık basamağından diğerine atladığında ani yön değiştirip girintili çıkıntılı görünebilir.

Ayarı değiştirdiğinizde şunlar olur:
* **Değeri artırırsanız (daha düşük hassasiyet):** Cura çok daha hızlı dilimler, ancak modele yakın dallar basamaklı ve zikzaklı çıkar. Bu zikzaklı yapı dalı zayıflatır ve baskı sırasında kırılıp baskının bozulma riskini artırır.
* **Değeri düşürürseniz (daha yüksek hassasiyet):** Dallar pürüzsüz ve sağlam basılır, ama bilgisayarın dilimleme süresi uzar.
