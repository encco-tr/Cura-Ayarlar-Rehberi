Nozul Isınma Hızı (Heat Up Speed)
====
Nozulunun saniyede kaç derece ısındığını Cura'ya bildirir. Çift veya çoklu kafalı yazıcılarda kafa değişiminden önce diğer nozulu ısıtmaya ne zaman başlanacağını hesaplamaya yarar.

![Nozul değişiminden önce ön ısıtma zamanlaması](../../../articles/images/temperature_regulation.svg)

Nozul değiştirirken Cura, diğer nozul işini bitirmeden önce sıradaki nozulu ısıtmaya başlar ki tam zamanında baskıya hazır olsun. Bunun için mevcut sıcaklıkla hedef sıcaklık arasındaki farkı bu ısınma hızına bölerek ön ısıtma süresini hesaplar.

* **Gerçekte ayarlanandan daha hızlı ısınırsa:** Sıradaki nozul, diğer kafa işini bitirmeden hedef sıcaklığa ulaşır. Beklerken filament sızdırır ve plastik nozul içinde fazla bekleyip yanarak [eksik filament akışına (underextrusion)](../troubleshooting/underextrusion.md) yol açabilir.
* **Gerçekte ayarlanandan daha yavaş ısınırsa:** Yazıcı nozul değişiminde yeni nozulun ısınmasını bekler ve baskı süresi uzar. Bekleme boyunca önceki nozul da son baskı sıcaklığında tutulur (soğursa sonraki katmanlarda bekleme süresi katlanarak büyür); bu da önceki nozulda sızdırmaya ve plastiğin bozulmasına neden olur.

Isınma hızı sabit değildir; soğukken hızlı ısınır, hedef sıcaklığa yaklaştıkça PID kontrolü devreye girip aşımı önlemek için ısıtmayı yavaşlatır. İnce ayar için nozulun [bekleme sıcaklığından](../material/material_standby_temperature.md) [başlangıç baskı sıcaklığına](../material/material_initial_print_temperature.md) çıkış süresini ölçebilirsin. Küçük baskılarda nozul tam soğumadan tekrar ısınacağı için bu hız değerini biraz düşürebilirsin.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
