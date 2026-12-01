Çizgi Bitmeden Akışı Erken Kesme (Enable Coasting)
====
Bu ayar açıldığında, yazıcı bir duvar sırasını tamamlamadan hemen önce filament basmayı durdurur. Amaç, nozulun son küçük mesafeyi içeride biriken basınçla tamamlayıp boşalmasıdır; böylece katman birleşim izi (dikiş izi) küçülür ve sonraki boşta geçişte ipliklenme azalır.

![Katman görünümünde akışı erken kesme açıkken dikiş izinin yerini görmek kolaylaşır çünkü orada boşta geçiş hareketi oluşur](../../../articles/images/coasting_enable.png)

* **Ne zaman açmalı?** Duvarlarda kalın ve şişkin dikiş izleri görüyorsan bu ayar izi küçültmeye yarar. Mantık olarak [Dış Duvar Silme Mesafesi (Outer Wall Wipe Distance)](../shell/wall_0_wipe_dist.md) ayarının tersidir; bu yüzden bu ayarı açmadan önce ilk olarak silme mesafesini düşürmeyi denemek daha iyi bir fikirdir.
* **Riski ve yazıcı tipine göre etkisi:** Akışı erken kesmek teoride her zaman hafif eksik plastik basmaya yol açar; bunun baskıda boşluk olarak görünüp görünmeyeceği ayara bağlıdır. **Direct Drive (doğrudan beslemeli)** yazıcılarda akış tepkisi hızlı olduğu için daha verimli çalışır, ancak [erken kesilen akış hacmini](coasting_volume.md) Bowden sistemlere göre daha düşük tutmalısın. **Bowden (uzun hortumlu)** sistemlerde basıncı hassas kontrol etmek zor olduğu için dikiş izini azaltacak tam ayarı tutturmak daha güçtür.
