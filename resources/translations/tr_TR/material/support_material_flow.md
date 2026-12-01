Destek Akışı (Support Flow)
====
Bu ayar, modelin altını tutan destek yapılarının filament akışını baskının geri kalanından bağımsız olarak ayarlar.

* **Artırırsan / Azaltırsan:** Desteğin sağlamlığını, plastik akışını veya modele tutunma gücünü hızlıca değiştirebilirsin. Aynı etkiyi [destek çizgi genişliği](../resolution/support_line_width.md) ve [çizgi aralığı](../support/support_line_distance.md) ile de yakalamak mümkündür.
* **Destek zayıf veya bozuk çıkıyorsa:** Akışı artırmak geçici bir çözümdür; asıl olarak [destek baskı hızını](../speed/speed_support.md) ve [baskı sıcaklığını](material_print_temperature.md) gözden geçir. Parçanın kendi hızıyla destek hızı arasında çok fark varsa nozul basıncı dengesizleşir.
* **Desen kaynaklı sorun:** Desteklerde akış bozulmasının bir diğer yaygın sebebi, [destek desenindeki](../support/support_pattern.md) çizgilerin aynı katmanda birbirinin üzerinden çok fazla geçmesidir. Gyroid veya Zigzag gibi kendi üzerinden geçmeyen bir desen seçmek sorunu çözebilir.
