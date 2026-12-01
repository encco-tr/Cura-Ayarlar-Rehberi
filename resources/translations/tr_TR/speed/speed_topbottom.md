Üst ve Alt Yüzey Hızı (Top/Bottom Speed)
====
Modelin üst ve alt yüzeylerinin basım hızını genel yazdırma hızından ayrı olarak ayarlamanı sağlar.

![Farklı hızlarda basılmış yapıların görünüm farkı](../../../articles/images/speed_difference.png)

Modelde havada kalan yatay veya çok yatık eğimler varsa bu hızı düşük tutmak, yoksa yüksek tutmak mantıklıdır.

* **Hızı düşürürsen:**
  * Baskı süresi ciddi oranda uzar. Üst ve alt yüzey çizgileri uzun olduğu için ivme veya köşe dönüş sertliği (Jerk) yerine doğrudan bu hız ayarı toplam süreyi belirler.
  * Düz ve yatığa yakın sarkmalar daha temiz çıkar; çünkü yavaş giderken filament gergin kalır ve fanlar plastiği soğutmaya daha çok vakit bulur. (Çok dik eğimlerde bu yüzeyler dışarıda kalmadığı için etkisi azdır.)
  * İç dolgunun üzerine basılan en üst yüzey de aynı şekilde daha düzgün ve pürüzsüz oturur.
  * Yazıcı ve tabla daha az titrer, yüzey kalitesi yükselir.
* **Hızı artırırsan:** Sarkma olmayan modellerde baskı süresini epey kısaltırsın.

**Not:** Bu ayarın ilk katmanların tablaya tutunmasına belirgin bir etkisi yoktur; ilk birkaç katmanda [İlk Katman Yazdırma Hızı](speed_print_layer_0.md) geçerlidir.
