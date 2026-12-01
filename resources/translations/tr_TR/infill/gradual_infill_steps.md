Kademeli İç Dolgu Basamak Sayısı (Gradual Infill Steps)
====
Kademeli iç dolgu, üst yüzeyi destekleyecek kadar yoğunluğu üst katmanlarda tutup alt katmanlara indikçe iç dolguyu seyrelterek zamandan ve filamentten tasarruf etmeni sağlar. Bu ayar, dolgu yoğunluğunun kaç basamakta azaltılacağını belirler.

Her basamakta dolgu oranı yarı yarıya düşer. Örneğin %20 iç dolgu ve 2 kademeli basamak seçtiğinde, alt katmanlara indikçe yoğunluk sırasıyla %10 ve %5 olur.

![Normal iç dolgu](../../../articles/images/gradual_infill_disabled.png)
![3 basamaklı kademeli iç dolgu](../../../articles/images/gradual_infill_step_height_large.png)

* **Ne zaman kullanmalı?** Görsel kalite odaklı baskılarda üst yüzeyin çökmesini engellemek isterken parçanın altını gereksiz yere filamentle doldurmamak için idealdir.
* **Recommended (Önerilen) moddaki "Gradual Infill" kutucuğunu işaretlersen, bu ayar otomatik olarak 5 basamağa çıkarılır ve iç dolgu yoğunluğu %90 yapılır. Böylece parçanın en üstü %90 yoğunlukla taş gibi desteklenirken, en alt kısımları %2,8 yoğunlukla çok hafif basılır.**
