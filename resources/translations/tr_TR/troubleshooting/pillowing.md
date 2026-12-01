Üst Yüzeyde Kabarma ve Delikler (Pillowing)
====
Üst yüzeyde kabarma (pillowing), modelin üst kısmındaki iç dolgu çizgilerinin arasında küçük şişkinliklerin veya deliklerin oluşması sorunudur. En çok, yüksek filament akış hızıyla basılan düz üst yüzeylerde görülür.

![Üst yüzeyde belirgin kabarmalar ve küçük delikler](../../../articles/images/pillowing.jpg)

Neden Oluşur? (Causes)
----
Bu sorun, baskının üst yüzeyinde kabarmaya yol açan birkaç etkenin bir araya gelmesiyle ortaya çıkar:

* **Kenarlardan sıkışma ([çarpılma / warping](warping.md)):** Üst yüzeydeki o belirgin şişkinlik aslında bir tür çarpılma etkisidir. Dış duvarlar ve altındaki iç dolgu daha önce basıldığı için, üst yüzey basılırken soğuyup hafifçe büzüşürler. Büzüşen duvarlar ve iç dolgu, üst yüzey çizgilerini içe doğru sıkıştırarak yukarı kabarmalarına neden olur.
* **İç dolgu boşluğunda sarkma:** Üst yüzey çizgileri, iç dolgu çizgileri arasındaki boşlukları köprüleyerek kapatır. Soğutma yetersiz kalırsa plastik biraz sarkar ve çizgiler birbirine iyi tutunamaz; aralarında boşluklar kalır. Bu boşlukların kapanması için birkaç üst katman daha gerekir.
* **Neden aşağı değil de yukarı kabarır?** Aslında iki yöne de olabilir ama genelde yukarı doğru kabarır; çünkü nozul üst yüzey üzerinden geçerken sıcak plastiği hafifçe yukarı çeker. Bir kez yukarı doğru kıvrılan çizgileri büzüşme (warping) etkisi o konumda sabitler.

Nasıl Önlenir? (Prevention)
----
Cura'da üst yüzeydeki kabarma ve delikleri önlemek için şu ayarları değiştirebilirsiniz:
* [Üst Yüzey Kalınlığını (Top Thickness)](../top_bottom/top_thickness.md) artırın: Bu sorunu çözmenin en etkili yoludur. [Üst katman sayısı](../top_bottom/top_layers.md) arttıkça, yeni katmanlar alttaki yarım kapanmış boşlukların üzerine oturup yüzeyi pürüzsüzce kapatır. Katman yüksekliğiniz ne kadar inceyse, o katmanlar o kadar zayıf olacağı için daha fazla üst katmana ihtiyaç duyarsınız.
* [İç Dolgu Yoğunluğunu (Infill Density)](../infill/infill_sparse_density.md) artırın: İç dolgu sıklaştıkça üst yüzeyin köprüleyerek kapatması gereken boşluklar küçülür ve delik kalma riski azalır. Tüm baskı süresini ve malzemeyi artırmak istemiyorsanız [kademeli iç dolgu (Gradual Infill)](../infill/gradual_infill_steps.md) kullanabilirsiniz; böylece alt kısımlar seyrek kalırken sadece en üst yüzeyin altı sıklaşır.
* [Baskı sıcaklığını](../material/material_print_temperature.md) düşürün: Daha düşük sıcaklık, genel olarak boşluktan atlama (köprüleme) performansını artırır ve büzüşmeyi azaltarak üst yüzey kabarmasını önler.
* [Soğutma fanı hızını](../cooling/cool_fan_speed.md) artırın: İyi soğutma, plastiğin boşluklarda sarkmadan sertleşmesini sağlar ve köprülemeyi iyileştirir.
* [Üst ve alt yüzey baskı hızını](../speed/speed_topbottom.md) düşürün: Daha yavaş baskı köprülemeyi doğrudan düzeltir ve üstteki katmanların alttaki katmanlara daha iyi bastırılmasını sağlayarak deliklerin hızla kapanmasına yardımcı olur.
