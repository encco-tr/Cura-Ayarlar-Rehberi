Bekleme Sıcaklığı İçin En Kısa Süre (Minimal Time Standby Temperature)
====
Çoklu nozullu yazıcılarda bir nozul kısa süreliğine boşa çıktığında, nozulun soğutulup soğutulmayacağını belirleyen en kısa bekleme süresidir. Bekleme bu süreden kısaysa nozul soğumaz, [son baskı sıcaklığında](../material/material_final_print_temperature.md) beklemeye devam eder.

* **Sıcaklık dalgalanmasını önler:** Nozulu ısıtan PID kontrolcüsü, çok kısa aralıklarla "soğu-ısın" komutu alırsa ısıyı doğru tutturamaz ve sıcaklıkta büyük iniş çıkışlar olur. Bu süreyi yüksek tutarak kısa molalarda [bekleme sıcaklığına](../material/material_standby_temperature.md) düşmesini engelleyebilirsin.
* **Süreyi düşürünce ne olur?** Yazıcının PID ayarı çok iyiyse ve hızlı sıcaklık değişimlerine kolay ayak uydurabiliyorsa bu süreyi düşürebilirsin. Böylece bekleyen nozulun içindeki filament gereksiz yere yanıp bozulmaz.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
