Üst/Alt Yüzey Halkalarını Birleştir (Connect Top/Bottom Polygons)
====
Üst ve alt yüzeylerde "Eşmerkezli (Concentric)" desen kullandığında, ayrı ayrı duran kapalı halkaları birbirine bağlayarak nozulun tek bir sürekli yol izlemesini sağlar.

![Eşmerkezli desende ayrı ayrı oluşan halkalar](../../../articles/images/connect_skin_polygons_original.png)
![Birbirine bağlanarak tek çizgi haline gelmiş halkalar](../../../articles/images/connect_skin_polygons_enabled.png)

* **Açtığında:** Nozulun halkalar arasında boşta zıplamasını büyük ölçüde engeller. Ancak bağlantı yerlerinde keskin dönüşler oluştuğu için yazıcı sürekli hızlanıp yavaşlamak zorunda kalır; bu da süreden kazanacağın zamanı neredeyse sıfırlar.
* **Görünüm etkisi:** Bağlantıların oluşturduğu kıvrımlı geçiş izi dışarıdan bakıldığında fark edilir ve modele farklı bir görsel doku katar.

*Not: [Ekstra Yüzey Duvar Sayısı](skin_outline_count.md) ayarıyla eklenen duvarlar bu birleştirmeye dahil edilmez.*
