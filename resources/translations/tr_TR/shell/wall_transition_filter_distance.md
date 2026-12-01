Duvar Geçiş Filtresi Mesafesi (Wall Transitioning Filter Distance)
====
İnce parçalarda duvar kalınlığı tam sınırda kaldığında Cura sürekli duvar sayısını değiştirip durabilir, bu da çok fazla boş hareket ve akış değişimiyle baskıyı bozar. Bu ayar, belirli bir mesafe içinde duvar sayısı sürekli eski haline dönüp duruyorsa o gereksiz geçişlerin filtrelenip temizlenmesini sağlar.

![Filtre olmadan 2 ve 3 duvar arasında gidip geliyor](../../../articles/images/wall_transition_filter_off.png)
![Filtre ile artık dalgalanmıyor](../../../articles/images/wall_transition_filter_on.png)

Bir geçiş filtrelendiğinde, Cura duvar sayısını değiştirmek yerine mevcut duvarların genişliğini esnetir ve bu esneme [Minimum Duvar Çizgi Genişliği](min_wall_line_width.md) sınırını aşabilir. Ancak bu sapma [Duvar Geçiş Filtresi Payı](wall_transition_filter_deviation.md) ile sınırlıdır; genişlik farkı o sınırı aşarsa geçiş iptal edilmez. Özellikle düşük çözünürlüklü 3D modellerdeki kavisli ince duvarlarda görülen duvar atlama sorununu önler.

Bu mesafeyi **artırdığınızda** şunlar olur:
* Gereksiz minik çizgi parçaları ortadan kalkar, baskı daha hızlı biter ve dış yüzey daha pürüzsüz olur.
* Parçanın daha geniş bir kısmında aşırı ince veya aşırı kalın çizgiler basılır; zorlu filamentlerde akış sorunları yaşanabileceği için dikkatli kullanılmalıdır.

**Bu ayar şu an kullanıcı arayüzünde gizlidir; filtre davranışı yalnızca [Duvar Geçiş Filtresi Payı](wall_transition_filter_deviation.md) üzerinden ayarlanabilir. Ayar sadece normal duvarları değil; ek üst/alt yüzey duvarlarını, destek duvarlarını, iç dolgu duvarlarını ve eş merkezli desenleri de etkiler.**
