Duvar Geçiş Filtresi Payı (Wall Transitioning Filter Margin)
====
Bazı modellerin ince duvarları tam duvar sayısının değişeceği sınır kalınlıkta olduğu için, parça kalınlığı neredeyse hiç değişmese bile Cura sürekli 2 duvar ile 3 duvar arasında gidip gelebilir. Bu kararsızlık bolca akış değişimi ve boş hareket yaratıp baskı kalitesini bozar; bu ayar ise kısa sürede tekrar eski duvar sayısına dönülecek geçişleri filtreleyip ortadan kaldırır.

![Düşük filtre payında 2 ve 3 duvar arasında gidip geliyor](../../../articles/images/wall_transition_filter_off.png)
![Yüksek filtre payında artık dalgalanmıyor](../../../articles/images/wall_transition_filter_on.png)

Filtre devreye girdiğinde, sürekli duvar değiştirip durmak yerine mevcut çizgilerin geçici olarak biraz daha ince veya kalın basılmasına izin verilir. Bu ayar, çizgilerin [Minimum Duvar Çizgi Genişliği](min_wall_line_width.md) sınırından ne kadar sapabileceğini (genişleyip daralabileceğini) kontrol eder. Özellikle kavisli ama düşük çözünürlüklü (köşeli üçgenlerden oluşan) 3D modellerde iç ve dış yüzey çizgileri tam hizalanmadığı için oluşan bu duvar atlama sorununu çözmede çok işe yarar.

Bu payı **artırdığınızda** şunlar olur:
* Kısa ve gereksiz çizgi parçaları oluşmaz, baskı hızlanır ve yüzey daha pürüzsüz görünür.
* Ancak çizgi genişlikleri aşırı incelip kalınlaşabileceği için nozuldan plastik akışı düzensizleşebilir; basması zor filamentlerde aşırı yüksek değerlere çıkmamak daha güvenlidir.

**Bu ayar yalnızca dış duvarlar için değil; ek üst/alt yüzey duvarları, destek duvarları, iç dolgu duvarları ve eş merkezli (concentric) desenler için de geçerlidir.**
