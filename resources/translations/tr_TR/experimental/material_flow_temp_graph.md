Akış-Sıcaklık Grafiği (Flow Temperature Graph)
====
[Otomatik Sıcaklık](material_flow_dependent_temperature.md) açıkken, hangi filament akış hızında kaç derece sıcaklıkta baskı alınacağını bu grafikle tanımlarsınız. Hızlı basılan katmanlarda plastiğin akışkanlığını artırmak için sıcaklığı yukarı çekmenizi sağlar.

* **Değer formatı:** Değerler `[<akış>, <sıcaklık>]` biçiminde, virgülle ayrılmış koordinatlar olarak girilir. Akış hızı her katman için ortalama alınarak milimetreküp/saniye (`mm³/s`) cinsinden hesaplanır, sıcaklık ise santigrat derece (`°C`) cinsindendir.
* **Ne işe yarar?** Yavaş basılan üst ve alt yüzeyler ile hızlı basılan iç dolgu arasındaki gibi büyük akış farklarında eksik veya fazla plastik basılmasını azaltarak daha temiz yüzey elde etmeyi amaçlar.
* **Riski nedir?** Pek çok yazıcıdaki PID sıcaklık kontrolcüsü, sık sık değişen sıcaklık komutlarına sert tepki verir ve nozul sıcaklığının aşırı dalgalanmasına neden olabilir.

**Bu ayar şu anda Cura arayüzünde görünmemektedir ve etkinleştirilemez.**
