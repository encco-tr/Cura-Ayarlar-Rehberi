Nozul Soğuma Hızı (Cool Down Speed)
====
Bu ayar, ısıtma kapalıyken nozulunun ne kadar hızlı soğuduğunu Cura'ya bildirir. Çift veya çoklu kafalı yazıcılarda nozul değişiminden önce soğutmayı ne zaman başlatacağını hesaplamaya yarar.

![Nozul değişiminden önce ön ısıtma ve soğutma zamanlaması](../../../articles/images/temperature_regulation.svg)

Nozul değiştirirken Cura, aktif nozul işini bitirmeden biraz önce ön soğutmayı başlatır ki beklerken ucundan fazla filament sızmasın. Ayrıca nozulun boştayken ne kadar soğuduğunu tahmin edip sırası geldiğinde tekrar ısıtması gereken süreyi hesaplar.

* **Gerçekte ayarlanandan daha hızlı soğursa:** Nozul, Cura'nın tahmininden önce bekleme sıcaklığına düşer. Sırası geldiğinde tekrar ısıtması beklenenden uzun sürer ve yazıcı nozul değişim noktasında beklemek zorunda kalır.
* **Gerçekte ayarlanandan daha yavaş soğursa:** Cura ön ısıtma komutu verdiğinde nozul hâlâ sıcak olur ve sırası gelmeden baskı sıcaklığına ulaşır. Beklerken filament sızdırır ve nozul içindeki plastik fazla ısınıp bozulabilir.

Soğuma hızı her derecede sabit değildir; nozul çok sıcakken hızlı soğur, bekleme sıcaklığına yaklaştıkça soğuma yavaşlar. İnce ayar yapmak için nozulun [son baskı sıcaklığından](../material/material_final_print_temperature.md) [bekleme sıcaklığına](../material/material_standby_temperature.md) düşme süresini ölçüp değeri buna göre girebilirsin. Küçük parçalarda nozul daha sık sıcak kaldığı için soğuma hızını biraz artırmak işe yarar.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
