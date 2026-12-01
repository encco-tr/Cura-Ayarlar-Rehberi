Otomatik Sıcaklık (Auto Temperature)
====
Bu ayar, nozuldan çıkan filament akış hızına göre baskı sıcaklığını otomatik olarak ayarlar. Yazıcı hızlandığında plastiğin daha rahat akması için sıcaklığı biraz yükseltir, yavaşladığında düşürür.

* **Nasıl çalışır?** Saniyedeki milimetreküp cinsinden ortalama filament akışı hesaplanır ve [Akış-Sıcaklık Grafiği](material_flow_temp_graph.md) üzerinden o hıza uygun sıcaklık seçilir. Bu ayar açıldığında normal [baskı sıcaklığı](../material/material_print_temperature.md) ayarı devre dışı kalır ve hesaplanan sıcaklık kullanılır.
* **Ne zaman işe yarar?** Aynı baskı içinde hız ve akış miktarının çok değiştiği yerlerde (örneğin yavaş basılan üst ve alt yüzeylerden hızlı basılan iç dolguya geçerken) fazla veya eksik plastik basmayı azaltıp baskı kalitesini artırmayı hedefler.
* **Riski nedir?** Çoğu yazıcıda sıcaklığı kontrol eden PID sistemi, kısa sürede art arda gelen sıcaklık değişimlerine aşırı tepki verir. Bu da nozul sıcaklığının dengesizleşip hedeflenenden çok farklı değerlere sapmasına yol açabilir.

**Bu ayar şu anda Cura arayüzünde görünmemektedir ve etkinleştirilemez.**
