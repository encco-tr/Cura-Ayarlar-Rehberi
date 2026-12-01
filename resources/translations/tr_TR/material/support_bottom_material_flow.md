Destek Tabanı Akışı (Support Floor Flow)
====
Bu ayar, desteğin modelin üst yüzeyine oturduğu alt temas katmanının (destek tabanının) filament akışını diğer destek kısımlarından ayrı ayarlar.

* **Artırırsan / Azaltırsan:** Destek tabanındaki akış eksikliğine veya desteğin modele ne kadar sıkı yapışacağına hızlıca ince ayar yapabilirsin. Aynı etki [çizgi genişliği](../resolution/support_bottom_line_width.md) veya [çizgi aralığı](../support/support_bottom_line_distance.md) ile de sağlanabilir ama akışı değiştirmek genelde daha pratiktir.
* **Akış sorunu varsa:** Önce [destek tabanı hızına](../speed/speed_support_bottom.md), [baskı sıcaklığına](material_print_temperature.md) ve [çizgi genişliğine](../resolution/support_bottom_line_width.md) bak. Katmandaki diğer kısımlarla akış farkı çok büyükse veya çizgi çok inceyse nozul düzgün basamayabilir.
* **Çift nozul kullanıyorsan:** Destek arayüzü [farklı bir malzemeyle](../support/support_interface_extruder_nr.md) basılıyorsa, yeni malzemenin akmaya başlaması için zaman yetmiyor olabilir; bunu çözmek için [temizlik kulesini](../dual/prime_tower_enable.md) açabilir veya [destek tabanı alanını](../support/support_bottom_offset.md) genişletebilirsin.
* **Destek modele fazla yapışıyorsa:** Akışı kısmak yerine [çizgi genişliğini](../resolution/support_bottom_line_width.md) ayarlamak genelde daha etkilidir; çünkü aynı dolgu oranını korurken çizgi aralıklarını değiştirip sökülmeyi kolaylaştırır.
