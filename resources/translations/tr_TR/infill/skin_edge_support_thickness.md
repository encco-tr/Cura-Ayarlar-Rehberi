Yüzey Kenarı Destek Kalınlığı (Skin Edge Support Thickness)
====
İçbükey veya kademeli modellerde üst yüzeyin bir kenarı iç dolgunun ortasında, havada bitebilir. Bu ayar, o kenarın hemen altına iç dolgunun içinden geçen ekstra bir destek çizgisi ekleyerek sarkmayı azaltır.

![Yüzey kenarı alttan iç dolguyla yeterince desteklenmiyor](../../../articles/images/skin_edge_support_thickness_0.png)
![Yüzey kenarının altına iç dolgu içinden bir destek çizgisi çekiliyor](../../../articles/images/skin_edge_support_thickness.png)

Tek bir katmandaki çizgi boşlukta yine sarkabileceği için bu çizgi alt alta birkaç katmana basılır. Buradan o desteğin milimetre cinsinden dikey kalınlığını ayarlarsın; istersen doğrudan [katman sayısını](skin_edge_support_layers.md) da belirleyebilirsin.

Kalınlığı artırdığında:
* **Görünüm:** Üst yüzey kenarı alttan daha sağlam desteklenir; köprüleme düzgün yapıldığı için üst yüzey daha pürüzsüz görünür.
* **Süre ve maliyet:** Baskı süresi biraz uzar ve bir miktar fazla filament kullanılır.

İç dolgu oranın yüksekse üst yüzeye pek katkısı olmaz, hatta iç dolguda [aşırı filament akışına](../troubleshooting/overextrusion.md) sebep olabilir. Yüksek dolguda `0 mm` bırakmak en iyisidir.
