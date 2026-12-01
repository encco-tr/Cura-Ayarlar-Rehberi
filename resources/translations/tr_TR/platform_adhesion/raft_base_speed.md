Alt Taban İlk Katman Hızı (Raft Base Print Speed)
====
Alt tabanın (Raft) doğrudan tablaya basılan en alt katmanının baskı hızını ayarlar. Bu hız, alt tabanın orta ve üst katmanlarından bağımsız olarak belirlenir.

![Alt tabanın tabana değen ilk katmanını gösteren şema](../../../articles/images/raft_dimensions_simplified.svg)

* **Azaltırsanız (yavaşlatırsanız):** Filament tablaya daha rahat yayılır, temas yüzeyi büyür ve tutunma güçlenir. Ayrıca plastik daha uzun süre sıcak kaldığı için iç gerilimi azalır; bu iki etki birleşince köşelerden kalkma (warping) ihtimali düşer. Bu yüzden en alt katman genelde diğerlerinden yavaş basılır.
* **Çok yavaşlatırsanız:** Baskı süresi gereğinden fazla uzar.
* **Hangi hız nereyi etkiler?** Alt taban kullanırken [ilk katman baskı hızı](../speed/speed_print_layer_0.md) ayarı alt tabanın değil, modelin kendi ilk katmanının hızını yönetir. Alt taban içindeki plastik basmadan yapılan geçişler ise normal [boşta hareket hızı](../speed/speed_travel.md) ile yapılır.
