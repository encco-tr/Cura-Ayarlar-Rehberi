Ağaç Destek (Tree Support)
====
Havada kalan kısımları tutmak için klasik düz kolonlar yerine tabladan ince bir gövdeyle başlayıp dallanarak büyüyen akıllı bir destek yapısı oluşturur.

![Havada kalan eğimi tutan ağaç benzeri destek yapısı](../../../articles/images/support_structure_tree.png)

Ağaç destek, engellerin etrafından dolaşarak mümkün olduğunca doğrudan baskı tablasından yükselir ve modelin yüzeyinde iz bırakmaz. Tabladan ulaşamadığı durumlarda ise süreyi ve filamenti azaltmak için sarkmaya en yakın model yüzeyinin üstünden başlar. Dalların kendi içinde sarkma yapmaması için eğimi [Ağaç Destek Dal Açısı](../support/support_tree_angle.md) ile sınırlanır; bu açı aynı zamanda dalların engellerden ne kadar dolaşabileceğini ve gövdenin hangi yükseklikte dallanmaya başlayacağını etkiler.

Varsayılan olarak içi boştur ancak kıvrımlı yapısı çoğu zaman tek başına yeterince dayanıklıdır. Yine de daha fazla sağlamlık istersen [Destek Yoğunluğu](../support/support_infill_rate.md) gibi normal destek ayarlarıyla içini güçlendirebilirsin.

* **Az filament ve kısa süre:** Normal desteğe göre genelde %25 ile %50 arasında daha az malzeme harcar, baskı süresini ve maliyeti ciddi oranda düşürür.
* **Daha temiz yüzey ve kolay söküm:** Parçayla aynı filamentle basıldığında havada kalan eğimlerin alt yüzeyi daha düzgün çıkar, parça üstünde daha az iz kalır ve elle sökmek çok daha kolaydır.
* **Yavaş dilimleme:** Dilimleme süresi klasik desteğe göre çok daha uzundur; özellikle yüksek modellerde biraz sabır gerekir.
* **Zor filamentlere uygun değildir:** İnce dalları basarken filament akışı sık sık durup başladığı için PVA veya esnek (TPU) gibi basması zor malzemelerde sorun çıkarabilir.
* **Düz mekanik parçalarda sınırları:** Düz ve geniş eğimli mekanik yüzeylerin altına yeterince dal atamayıp desteği zayıf bırakabilir.
* **Normal destekle aynı anda açma:** İkisini birden aktif etmek önerilmez; destekler iç içe geçip aşırı plastik basılmasına yol açar.
