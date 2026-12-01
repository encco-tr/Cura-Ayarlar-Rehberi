İç Dolgu Eğim Açısı (Infill Overhang Angle)
====
İç dolgu desteği (Infill Support) açıkken, modelin içinde havada kalan eğimlerin kaç dereceden itibaren alttan iç dolguyla destekleneceğini ayarlarsın. Normal dış desteklerdeki [Destek Açısı](../support/support_angle.md) ayarıyla aynı mantıkta çalışır.

![Düşük açı verildiğinde daha fazla destek atılır](../../../articles/images/infill_support_angle_low.png)
![Yüksek açı verildiğinde daha az destek atılır](../../../articles/images/infill_support_angle_high.png)

Açıyı artırdıkça iç dolgu üst yüzeyi daha az yerden destekler:
* **Artıları:** Baskı süresi kısalır ve filamentten tasarruf edersin.
* **Eksileri:** Üst yüzey alttan daha az tutulduğu için biraz daha fazla sarkabilir.
* **`0°` değeri:** Normal iç dolgu gibi çalışır, her yeri destekler.
* **`90°` değeri:** İç dolguyu tamamen ortadan kaldırır.
