Kafayı Kaldırma (Lift Head)
====
Çok küçük veya ince katmanlarda yazıcı ne kadar yavaşlarsa yavaşlasın soğumaya vakit kalmıyorsa, baskı kafasını yukarı kaldırıp bir kenarda bekleterek katmanın soğumasını sağlar.

Normalde [Minimum Katman Süresi](cool_min_layer_time.md) dolana kadar yazıcı yavaşlayarak katmanı soğutmaya çalışır ve en fazla [Minimum Baskı Hızı](cool_min_speed.md) sınırına kadar düşer. Ancak bu hızda bile katman hemen bitiyorsa, bu ayar sayesinde baskı kafası katman biter bitmez yukarı kalkar ve süre dolana kadar bekleyip sonraki katmana öyle geçer.

![Minimum katman süresine ulaşıldığında baskı kafası yukarı kalkabilir](../../../articles/images/cool_fan_speed.svg)

Baskı kafası her zaman sabit olarak **3 mm** yukarı kalkar; şu an bu mesafeyi değiştiren ayrı bir ayar yoktur.

**Açınca veya kapatınca ne değişir?**
* **Açınca:** Sıcak nozul küçük parçanın tepesinde bekleyip plastiği iyice eritmez; kafa 3 mm yukarıda dururken soğutma fanı da parçaya üflemeye devam eder. Böylece ince detaylardaki erime, topaklanma ve sarkmalar belirgin şekilde azalır.
* **Risk (İpliklenme):** Kafanın yukarı kalkıp inmesi [Z Zıplatma (Z Hop)](../travel/retraction_hop.md) hareketine benzediği için parça üzerinde ince [ipliklenme](../troubleshooting/stringing.md) yapabilir. Yine de erimiş bozuk bir yüzey yerine ince iplikleri maket bıçağıyla temizlemek çok daha kolaydır.
* **Kapatınca:** Yazıcı hiç beklemeden hemen bir üst katmana geçer. Alt katman henüz tam katılaşmadığı için özellikle ince kulelerde ve sivri uçlarda şekil bozukluğu ve erime yaşanabilir.
