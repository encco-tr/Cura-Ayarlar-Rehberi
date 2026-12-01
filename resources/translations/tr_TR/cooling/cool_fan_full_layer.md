Normal Fan Hızına Ulaşma Katmanı (Regular Fan Speed at Layer)
====
Baskı başında [İlk Katman Fan Hızı](cool_fan_speed_0.md) değerinde düşük başlayan fanın, kaçıncı katmana gelindiğinde kademeli olarak [Normal Fan Hızı](cool_fan_speed_min.md) seviyesine çıkacağını belirler.

![Hangi fan hızının nerede kullanıldığı](../../../articles/images/cool_fan_speed.svg)

* İlk katmanların tablaya sağlam tutunabilmesi için sıcak kalması şarttır; erken soğuma kenarların yukarı doğru [kalkmasına (warping)](../troubleshooting/warping.md) ve parçanın tabladan sökülmesine yol açar. Üstteki ilk birkaç katman da hızlı soğursa büzülüp alt katmanı beraberinde çekebilir. Bu ayar sayesinde parça yeterince sertleşene kadar fanı düşük tutup kalkmayı önlersiniz.
* **Artırırsanız:** Parça tablaya daha sıkı tutunur, [yapışma sorunları](../troubleshooting/bed_adhesion_problems.md) azalır.
* **Azaltırsanız:** Tabla sıcaklığınız yüksekse ve tabanda [ilk katmanın tabana yayılması (fil ayağı)](../troubleshooting/elephants_foot.md) ya da sızma görüyorsanız bu katman sayısını düşürmek daha temiz bir alt kenar verir.
