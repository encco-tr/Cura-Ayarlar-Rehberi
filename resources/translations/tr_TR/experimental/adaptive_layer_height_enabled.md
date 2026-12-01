Değişken Katman Yüksekliği Kullan (Use Adaptive Layers)
====
Bu ayar, modelin şekline göre katman kalınlığını otomatik olarak değiştirir: yatık ve tatlı eğimli yüzeylerde pürüzsüzlük için katmanı inceltir, dik duvarlarda ise baskıyı hızlandırmak için kalınlaştırır. Böylece hem detaylı yerler temiz çıkar hem de toplam baskı süresi ciddi şekilde kısalır.

![Katman kalınlığı renk görünümünde ince katmanlar mavi, kalın katmanlar sarı gösterilir](../../../articles/images/adaptive_layer_height_enabled.png)

Cura bunu yaparken üst üste binen katman kenarları arasındaki yatay boşluğu [Basamak Genişliği](adaptive_layer_height_threshold.md) ayarındaki değerle sabit tutar. Yatık yüzeyde basamak izi olmasın diye dikeyde ince basar; dik duvarda kenarlar zaten üst üste geldiği için kalın basıp geçer. Aynı hizada hem yatık hem dik yüzey varsa tüm katman ince basılır (yukarıdaki görselde soldaki silonun ortasında olduğu gibi).

Katman kalınlığı bir anda değişip baskıyı bozmasın diye iki sınır bulunur: normal [Katman Yüksekliği](../resolution/layer_height.md) değerinden en fazla [Maksimum Sapma](adaptive_layer_height_variation.md) kadar uzaklaşılır ve katmanlar arası geçiş [Geçiş Adımı](adaptive_layer_height_variation_step.md) ile yumuşatılır.

Bu ayarı açınca şunlar değişir:

* **Süre ve görünüm:** Dik duvarlar kalın basıldığı için baskı süresi çok kısalır; yatık yüzeylerde de [basamaklanma (topografi) etkisi](../troubleshooting/topography.md) azalır.
* **Sarkma riski:** Katman kalınlığı değişse bile nozul sıcaklığı sabit kalır. Bu durum, normalde daha düşük sıcaklık isteyen havada kalan eğimlerde (sarkmalarda) yüzeyin hafif bozulmasına yol açabilir.
* **Yatay şerit izi:** Modelin sadece küçük bir çıkıntısı yüzünden tüm katman inceltilirse, o hizadaki dik duvarlarda yatay bant/parlaklık farkı göze batar.
* **Kalınlıkların şaşması:** Cura [Üst Yüzey Katman Sayısı](../top_bottom/top_layers.md) ayarını sabit tutup katmanları incelttiğinde, gerçek [Üst/Alt Yüzey Kalınlığı](../top_bottom/top_bottom_thickness.md) incelir ve üst yüzeyde kabarma / çökme izi oluşabilir. Ayrıca dikey kalınlığa bağlı şu ayarlar da istemeden şaşabilir:
  * [Üst Yüzey Kalınlığı](../top_bottom/top_thickness.md)
  * [Alt Yüzey Kalınlığı](../top_bottom/bottom_thickness.md)
  * [Genişleme İçin Maksimum Yüzey Açısı](../top_bottom/max_skin_angle_for_expansion.md)
  * [Kademeli İç Dolgu Adım Yüksekliği](../infill/gradual_infill_step_height.md)
  * [Kademeli Destek Dolgusu Adım Yüksekliği](../support/gradual_support_infill_step_height.md)
  * [İç Dolgu Katman Kalınlığı](../infill/infill_sparse_thickness.md)
  * [Destek Dolgusu Katman Kalınlığı](../support/support_infill_sparse_thickness.md)
  * [Destek Z Mesafesi](../support/support_z_distance.md)
  * [Destek Çatısı Kalınlığı](../support/support_roof_height.md)
  * [Destek Tabanı Kalınlığı](../support/support_bottom_height.md)
  * [Destek Sarkma Açısı](../support/support_angle.md)
  * [Destek Basamak Adım Yüksekliği](../support/support_bottom_stair_step_height.md)
  * [Kule Çatı Açısı](../support/support_tower_roof_angle.md)
  * [Sızıntı Kalkanı Açısı](../dual/ooze_shield_angle.md)
  * [Maksimum Model Açısı](../experimental/conical_overhang_angle.md)
