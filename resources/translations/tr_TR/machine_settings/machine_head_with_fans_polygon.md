Yazıcı Kafası ve Fan Çokgeni (Machine Head & Fan Polygon)
====
Yazıcı kafasının (soğutma fanları dahil) üstten bakıldığında nasıl bir alana sahip olduğunu Cura'ya tanıtır. Tabladaki birden fazla modeli [tek tek basma modunda](../blackmagic/print_sequence.md) basarken, kafanın az önce basılmış parçalara çarpıp devirmemesi için bu bilgi şarttır.

![Yazıcı kafası ölçüleri](../../../articles/images/head_dimensions.svg)
![Üstten bakıldığında yazıcı kafasının nozul konumuna göre şekli](../../../articles/images/machine_head_with_fans_polygon.png)

Bu ayar, nozul konumuna göre belirlenmiş koordinat noktalarından oluşan bir çokgendir ve tablada şu şekilde işler:
* **Çarpışma önleme:** Cura, tek tek baskı modunda her modelin etrafında bu ölçülere göre bir güvenli bölge oluşturur. Böylece parçaları kafanın çarpacağı kadar yakına yerleştirmeni engeller.
* **Güvenli sınır hesabı:** Boşta gezerken de çarpma olmaması için kafanın etrafını saran dışbükey bir sınır çizilir ve simetrik hale getirilir. Örneğin nozul kafanın sol tarafına daha yakınsa (yukarıdaki görseldeki gibi), yeni bir parça önceki modelin sağ tarafına daha yakın yerleştirilebilir; Cura baskı sırasını da çarpmayacak şekilde otomatik ayarlar.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez. Ancak tercihler penceresindeki ekli yazıcılar listesinden "Yazıcı Ayarları" ekranını açarak yazıcı kafasının sol, sağ, ön ve arka ölçülerini kabaca girebilirsin.**
