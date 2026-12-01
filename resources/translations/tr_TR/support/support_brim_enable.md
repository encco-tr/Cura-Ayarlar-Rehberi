Destek Tutunma Kenarlığı (Enable Support Brim)
====
Açıldığında, ilk katmanda desteğin bastığı alanın *iç kısmına* ekstra bir tutunma kenarlığı (Brim) çizer. İnce ve uzun desteklerin baskı sırasında tabladan kalkmasını veya devrilmesini engeller.

![Desteğin iç kısmına eklenen tutunma kenarlığı](../../../articles/images/support_brim_4mm.png)

- **Normal kenarlıktan farkı:** [Tabla Yapışma Türü](../platform_adhesion/adhesion_type.md) ayarında "Tutunma Kenarlığı (Brim)" seçiliyse o kenarlık desteğin *dışına* çizilir; bu ayar ise desteğin *içine* çizilir ve ikisi aynı anda çalışabilir.
- **Neden etkili:** [İlk Katman Destek Çizgi Aralığı](support_initial_layer_line_distance.md) ayarını daraltmak yerine tutunmayı doğrudan desteğin kenar hatlarında topladığı için köşelerden kalkmayı (warping) çok daha iyi önler.
- **Dikkat etmen gereken:** Sadece ilk katmanda basıldığı için baskı süresini ve malzeme tüketimini neredeyse hiç artırmaz; ancak zikzak (Zigzag) gibi destek desenlerini tabanda çok güçlendirdiği için desteği tabladan ayırmak biraz daha zorlaşabilir.
