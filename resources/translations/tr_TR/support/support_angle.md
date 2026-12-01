Destek Sarkma Açısı (Support Overhang Angle)
====
Modeldeki havada kalan eğimlerin hangi açıdan itibaren destekleneceğini belirler. Yazıcı kafasının desteksiz basabileceği maksimum eğim sınırını buradan ayarlarsın.

**Değeri düşürdükçe daha fazla yere destek atılır.**

![Düşük sarkma açısı daha fazla destek üretir](../../../articles/images/support_angle_low.png)
![Yüksek sarkma açısı daha az destek üretir](../../../articles/images/support_angle_high.png)
![Desteklenecek alanlar kırmızıyla gösterilir](../../../articles/images/support_angle_prepare_mode.png)

- **Değeri düşürdüğünde:** Aslında sarkmadan çıkabilecek daha dik eğimlere bile destek eklenir. Bu durum baskı süresini ve filament harcamasını artırır, ayrıca desteğin değdiği yerlerde daha fazla iz bırakır. Öte yandan, sarkmayı önlemek, ölçü hassasiyetini korumak ve eğimli alt yüzeylerin daha temiz çıkmasını sağlamak için bazen açıyı düşürmek şarttır.
- **Değeri yükselttiğinde:** Sadece çok yatay ve gerçekten havada kalan bölgelere destek atılır; baskı hızlanır, filament azalır ama sınırda kalan eğimlerde sarkma riski artar.
- **Tavsiye:** Destek ayarlarıyla oynarken mutlaka Önizleme (Preview) ekranından desteğin tam olarak nereye atıldığına bakıp bu açıyı ona göre ince ayarla.
