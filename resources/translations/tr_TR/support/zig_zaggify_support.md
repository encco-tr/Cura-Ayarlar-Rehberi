Destek Çizgilerini Birleştir (Connect Support Lines)
====
İnce şeritler halinde basılan desteklerin baskı sırasında devrilmesini önlemek için destek çizgilerinin uçlarını birbirine bağlar. Böylece destek hem daha sağlam durur hem de nozul sürekli kesinti yapmadan akıcı bir şekilde plastik basar.

![Birbirinden kopuk destek çizgileri](../../../articles/images/zig_zaggify_support_disabled.png)
![Uçları birbirine bağlanmış destek çizgileri](../../../articles/images/zig_zaggify_support_enabled.png)

Bu ayar açıldığında yazıcı bir destek çizgisini bitirip diğerine boşta geçmek yerine, destek alanının kenarından dönerek çizgileri tek bir sürekli hat (veya birkaç hat) haline getirir. Başlangıç noktası rastgele olduğu için bazen bir katmanda çizgiler bir uçtan, sonraki katmanda diğer uçtan bağlanır ve havada kalan kısa bağlantılar oluşabilir; ancak yine de kesintisiz filament akışı sağlar. Mantığı [İç Dolgu Çizgilerini Birleştir](../infill/zig_zaggify_infill.md) ayarıyla birebir aynıdır.

Açtığında neler değişir?
* **Daha dengeli destek:** İnce destek yapıları baskı sırasında kolay kolay devrilmez.
* **Kesintisiz filament akışı:** Akış hızı sabit kaldığı için destekleri sorun yaşamadan daha hızlı basabilirsin; özellikle basması zor destek filamentlerinde çok işe yarar.
* **Daha az geri çekme:** Destek basarken sürekli geri çekme (ipliklenmeyi önleme) yapılmadığı için dişlinin filamenti sıyırma riski azalır.
* **Süre ve filament:** Boşta gezme yerine ekstra çizgi çektiği için genellikle daha fazla filament harcar ve destek süresini biraz uzatır.

*Not: Zikzak (Zigzag) destek deseninde çizgiler zaten farklı bir yöntemle sürekli bağlı basıldığı için bu ayar o desende görünmez.*
