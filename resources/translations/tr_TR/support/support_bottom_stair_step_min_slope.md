Destek Basamağı Minimum Eğim Açısı (Support Stair Step Minimum Slope Angle)
====
Model yüzeyi belirli bir eğim açısına ulaşana kadar desteğin en altındaki merdiven basamağı desenini devre dışı bırakır.

![Eğim 10° olana kadar basamaklama kapalı](../../../articles/images/support_bottom_stair_step_min_slope_10.png)
![Eğim 30° olana kadar basamaklama kapalı](../../../articles/images/support_bottom_stair_step_min_slope_30.png)

Az eğimli yüzeylerde basamaklar [maksimum genişlik](support_bottom_stair_step_width.md) sınırına kadar genişleyip desteğin uzun boşluklardan atlama (köprüleme) yapmasını gerektirebilir; hatta küçük bir çukurda desteğin sadece basamak köşelerine basıp havada kalmış gibi durmasına yol açabilir. Bu ayarla basamakların sadece daha dik eğimlerde oluşmasını sağlarsın.

- **Açıyı artırırsan:** Cura yatık yüzeylerde basamak oluşturmaz, desteği doğrudan yüzeye oturtur. Destek çok daha sağlam olur ama sökmesi zorlaşır ve yüzeyde daha fazla iz kalır.
- **Açıyı azaltırsan:** Destek kolay sökülür ve altında daha temiz bir yüzey kalır; fakat desteği uzun boşluklara köprülemeye zorlayıp dengesizleştirebilirsin.
- **Pratik tavsiye:** Temiz bir yüzey için 5° veya 10° gibi düşük bir açıda bırakmak iyidir. Destek düz olmayan hafif eğimli bir yüzeye oturuyorsa katman önizlemesinden kontrol et; destek sallantıda görünüyorsa açıyı biraz yükselt.
