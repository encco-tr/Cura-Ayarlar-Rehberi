İç Dolgu Çizgi Yönleri (Infill Line Directions)
====
İç dolgu çizgileri standartta genelde 45 derece açıyla basılır. Bu ayar sayesinde çizgi açılarını değiştirerek parçanı belirli bir yöne karşı daha dayanıklı hale getirebilir veya Delta gibi farklı mekaniklere sahip yazıcılarda daha yüksek baskı ivmesi yakalayabilirsin.

![45 ve 135 derece varsayılan açılarla Lines iç dolgu](../../../articles/images/infill_pattern_lines.png)
![0 ve 30 derece özel açılarla Lines iç dolgu](../../../articles/images/infill_angles_0_30.png)

Değer, köşeli parantez içinde virgülle ayrılmış bir açı listesi olarak girilmelidir (örneğin `[0,30]`). `0` derece, Y eksenine paralel çizgiler basar; listedeki açılar katmanlar arasında sırayla dönüşümlü kullanılır.

* **Dayanıklılık:** Parça en yüksek sağlamlığı iç dolgu çizgilerinin uzandığı yönde gösterir. Parçanın yatayda belirli bir yönden gelen yüke dayanması gerekiyorsa çizgileri o yöne çevirmek çok işe yarar.
* **Varsayılanı kullanmak için:** Listeyi boş bırakman yeterlidir. Desene göre varsayılan açılar şunlardır:
  * "Cross" ve "Cross 3D" desenleri: `[22]` (çizgileri mümkün olduğunca köşegenlere yaklaştırır).
  * "Lines" ve "Zigzag" desenleri: `[45,135]` (standart Kartezyen yazıcılarda X ve Y motorları birlikte çalışıp en yüksek hıza çıkabilsin diye her katmanda iki çapraz yön arasında değişir).
  * Diğer tüm desenler: `[45]`.
