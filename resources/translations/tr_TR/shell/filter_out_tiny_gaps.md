Minik Boşlukları Görmezden Gel (Filter Out Tiny Gaps)
====
Duvarlar arasındaki boşlukları doldurmak yazıcıya fazladan boşta gezinme yaptırır ve çok ufak noktalarda nozuldan yeterli plastik akmaya fırsat kalmaz. Bu ayar açıkken Cura, doldurmaya değmeyecek kadar küçük boşlukları atlar.

![Dişlerin ucundaki minik boşluklar tek tek dolduruluyor](../../../articles/images/filter_out_tiny_gaps_disabled.png)
![Minik boşluklar elenmiş, yazıcı buraları doldurmadan geçiyor](../../../articles/images/filter_out_tiny_gaps_enabled.png)

* **Görünüm ve süre:** Nozul küçücük bir noktaya dokunup çıkarken genelde düzgün plastik bırakamaz, aksine yüzeyde pütür ve ipliklenme yapar. Bu ayarı açmak hem o gereksiz pütürleri önler hem de boşta gidip gelme süresini azaltır.
* **Hangi boşluklar atlanır?** Alanı, dış duvar çizgi kalınlığının karesinin 2 katından küçük olan yerler "minik boşluk" sayılır. Örneğin [Dış Duvar Çizgi Kalınlığı](../resolution/wall_line_width_0.md) 0.4 mm ise, alanı `0.4 × 0.4 × 2 = 0.32 mm²` altındaki boşluklar doldurulmaz.
