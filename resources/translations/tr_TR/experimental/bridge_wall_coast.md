Köprü Duvarında Akışı Erken Kesme (Bridge Wall Coasting)
====
Duvar sıraları bir boşluktan atlarken, köprü başlamadan hemen önce filament itmesi kısa süreliğine durdurulur. Bu sırada nozul içindeki basınçla kalan plastik akıp gider ve içerideki basınç düşer; buna [çizgi bitmeden akışı erken kesme (Coasting)](coasting_enable.md) denir ve bu ayar akışın köprüden ne kadar önce kesileceğini belirler.

Köprü bittikten sonra erken kesilen miktardaki plastik tekrar basılarak nozul içi basınç dengelenir; böylece toplamda eksik plastik basılmasının önüne geçilir.

![Köprünün bir tarafında akış kesilirken diğer tarafında basınç dengelemek için ekstra plastik basılıyor](../../../articles/images/bridge_skin_density_100.png)

Bu ayardaki değer doğrudan milimetre cinsinden bir mesafe değil, çarpan katsayısıdır. Akışın köprüden tam olarak ne kadar önce kesileceği şu etkenlere göre hesaplanır:
* Köprüye gelene kadar basılan duvarın uzunluğu (duvar ne kadar uzunsa erken kesme mesafesi de o kadar artabilir).
* Normal duvar basılırken nozuldan çıkan akış miktarı; bu da normal duvarın [hızına](../speed/speed_wall.md), [çizgi genişliğine](../resolution/wall_line_width.md), [akış oranına](../material/wall_material_flow.md) ve [katman yüksekliğine](../resolution/layer_height.md) bağlıdır (akış ne kadar fazlaysa erken kesme mesafesi o kadar uzar).
* Köprü duvarı basılırken nozuldan çıkan akış miktarı; bu da köprü duvarının [hızına](bridge_wall_speed.md) ve [akış oranına](bridge_wall_material_flow.md) bağlıdır (köprüde akış ne kadar yüksekse erken kesme mesafesi o kadar *kısalır*).

Nozul içindeki basıncı düşürmek önemlidir; çünkü nozul altında destek kalmadığı anda içeride sıkışan plastik dışarı fışkırıp havadaki çizgiyi aşağı doğru iter ve sarkmaya neden olur.

* **Artırırsan:** Köprüye girerken nozul içindeki basınç iyice düşer, sarkma azalır ve köprü çok daha düzgün çıkar.
* **Çok artırırsan:** Köprü başlamadan hemen önceki normal duvarda eksik plastik basma (incelme veya boşluk) oluşur ve bu iz dış yüzeyde net şekilde görünür.
