Tabla Isınmasını Bekle (Wait for Build Plate Heatup)
====
Baskı sırasında tabla sıcaklığı her değiştiğinde, yazıcının yeni sıcaklığa ulaşılana kadar durup beklemesini sağlar.

* **Açarsan:** İlk katmandan sonra [İlk Katman Tabla Sıcaklığı](../material/material_bed_temperature_layer_0.md) ile normal [Tabla Sıcaklığı](../material/material_bed_temperature.md) farklıysa, yazıcı yeni sıcaklık oturana kadar bekler. Ayrıca [tek tek basma modunda (One at a Time)](../blackmagic/print_sequence.md) bir sonraki modele geçilip tekrar ilk katman basılırken de tabla sıcaklığının ayarlanmasını bekler.
* **Kapatırsan:** Sıcaklık değişirken bekleme yapılmaz ve baskı süresi kısalır; ancak özellikle yeni bir modele geçerken tablanın istenen sıcaklığa ulaşmamış olması tutunma sorunlarına yol açabilir.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
