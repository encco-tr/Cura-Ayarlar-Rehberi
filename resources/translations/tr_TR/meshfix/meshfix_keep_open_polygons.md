Açık Yüzeyleri Koru (Keep Disconnected Faces)
====
Modelin dış yüzeyinde yırtık veya eksik bir parça varsa, Cura neresinin iç neresinin dış olduğunu anlayamadığı için o katmanları normalde hiç basmaz. Bu ayarı açtığınızda Cura, açık kalan katmanları silmek yerine eksik kısmı düz bir çizgiyle kapatıp baskıya dahil eder.

![Bu küpün bir köşesinde yüzey eksikliği var](../../../articles/images/meshfix_keep_open_polygons_shell.png)
![Ayar kapalıyken açık kalan katmanlar basılmıyor](../../../articles/images/meshfix_keep_open_polygons_disabled.png)
![Ayar açıkken eksik kalan kısım düz bir çizgiyle kapatılıyor](../../../articles/images/meshfix_keep_open_polygons_enabled.png)

* **Açıksa:** Küçük yüzey yırtıkları olan bozuk modellerdeki kayıp katmanlar kurtarılır. Cura'da X-Ray (X-ışını) görünümüne geçerseniz, bu ayarın kapatabileceği boşlukları kırmızı renkte görebilirsiniz.
* **Riskleri:** Modelde büyük delikler varsa Cura neresinin "iç taraf" olduğunu yanlış yorumlayabilir; boşluk olması gereken yerleri dolu basabilir veya tam tersini yapabilir.
