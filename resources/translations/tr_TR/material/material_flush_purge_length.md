Malzeme Değişiminde Temizleme Uzunluğu (Flush Purge Length)
====
Yazıcı aynı nozuldan farklı bir filamente geçeceği zaman, nozul içinde kalan eski malzemeyi dışarı atması gerekir. Bu ayar, eski filamenti tamamen temizlemek için ne kadar yeni filament itileceğini belirler.

* **Ne zaman geçerli olur:** Sadece farklı türde bir malzemeye geçiş yapıldığında devreye girer. Aynı filamentin boşalan makarasını yenisiyle değiştiriyorsan bunun yerine [farklı bir temizleme uzunluğu](material_end_of_filament_purge_length.md) kullanılır.

**Bu ayar şu anda Cura arayüzünde görünmez; yalnızca malzeme profilleri üzerinden tanımlanır ve Cura dilimleme sırasında bu değeri doğrudan kullanmaz. Ancak Cura'nın malzeme dosya formatını destekleyen yazıcılar, filament değişim adımını doğru yönetmek için bu değerden faydalanabilir.** İstersen baskıya sonradan eklenen (post-processing) bir komutla `M600` kodu yerleştirip yazıcıda filament değişimi tetikleyebilirsin.
