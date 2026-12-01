En Küçük Duvar Çizgi Genişliği (Minimum Wall Line Width)
====
İnce parçalar basarken Cura, duvar çizgilerini modelin tam kalınlığına uydurmak için çizgi genişliğini değiştirir veya duvar sayısını azaltır. Bu ayar, Cura'nın mevcut duvarları daha da inceltmek yerine bir duvar sırasını tamamen iptal edeceği alt sınırı belirler.

![Normalde boşluğu kapatmak için çizgiler genişletilir](../../../articles/images/min_wall_line_width_0_34.png)
![En küçük çizgi genişliğini düşürünce Cura daha fazla duvar sırası basmayı seçer](../../../articles/images/min_wall_line_width_0_1.png)

Farklı Duvar Sayılarında Nasıl Çalışır?
----
Ortada tek bir merkez çizgisi varsa ve [Duvar Genişliği Dağıtım Sayısı (Wall Distribution Count)](wall_distribution_count.md) `1` ise, bu ayar tam olarak yazdığı gibi çalışır: ortadaki çizgi bu sınırın altına düştüğü anda silinir ve diğer duvarlar genişletilir. Daha yüksek değerlerde ise hesaplama biraz daha değişiktir.

Bunu pratikte şöyle düşünebilirsin: Modelin toplam kalınlığını [normal çizgi genişliğine](../resolution/wall_line_width.md) böldüğünde ortaya küsuratlı bir duvar sayısı çıkar (örneğin `5.3` duvar genişliği). Cura bu küsurata (`0.3`) bakar; eğer bu değer En Küçük Duvar Çizgi Genişliği'nden büyükse fazladan bir duvar ekler ve duvarların genişliğini Dağıtım Sayısı'na göre paylaştırır.

![En Küçük Duvar Çizgi Genişliği, yeni duvar ekleme eşiğini sağa veya sola kaydırır](../../../articles/images/min_wall_line_width.svg)

Yani genişlik ayarı birden fazla duvara paylaştırıldığında, hiçbir çizgi bu ayarda yazdığın kadar aşırı incelmez. Örneğin ortadaki iki çizgi birden ayarlanıyorsa, çizgi genişliği normal genişlik ile En Küçük Duvar Çizgi Genişliği'nin ortalamasından daha aşağı düşmez.

Bu sınır [çift sayılı](min_even_wall_line_width.md) ve [tek sayılı](min_odd_wall_line_width.md) duvarlar için ayrı ayrı da ayarlanabilir. Hiç duvar basılmayan çok ince yerler içinse [En Küçük Detay Boyutu (Minimum Feature Size)](min_feature_size.md) ayarı devreye girer.

Ayar İpuçları
----
* Teoride bu değeri çizgi genişliğinin `%50`'si yapmak çizgileri normal genişliğe en yakın tutar; ama pratikte biraz daha yukarıda bırakmak daha iyidir. Yazıcılar nozuldan kalın çizgileri, nozuldan ince çizgilere göre çok daha rahat basar; ayrıca daha az çizgi basmak baskıyı hızlandırır.
* Akışkanlığı düşük (kıvamlı) filamentlerde veya çok hızlı baskılarda bu değeri biraz düşürmek gerekir. Aksi halde aşırı geniş çizgiler oluşur ve plastik yanlara yayılmaya vakit bulamaz.
* Değeri gereğinden fazla yükseltirsen duvarlar birbirine iyi yapışmaz ve parça dayanıksız olur.

**Bu ayar sadece normal dış duvarlar için değil; ek üst ve alt yüzey duvarları, destek duvarları, iç dolgu duvarları ve iç içe (concentric) desenler için de geçerlidir.**
