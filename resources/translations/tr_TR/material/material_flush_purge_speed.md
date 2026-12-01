Malzeme Değişiminde Temizleme Hızı (Flush Purge Speed)
====
Yazıcı aynı nozuldan farklı bir filamente geçerken nozul içinde kalan eski malzemeyi dışarı atmak zorundadır. Bu ayar, eski malzemeyi temizlerken besleme mekanizmasının yeni filamenti ne kadar hızlı iteceğini kontrol eder.

* **Ne zaman geçerli olur:** Sadece farklı bir malzeme türüne geçerken uygulanır. Aynı malzemenin biten makarasını yenilerken bunun yerine [farklı bir temizleme hızı](material_end_of_filament_purge_speed.md) kullanılır.

**Bu ayar şu anda Cura arayüzünde görünmez; yalnızca malzeme profilleri üzerinden tanımlanır ve Cura dilimleme sırasında bu değeri doğrudan kullanmaz. Ancak Cura'nın malzeme dosya formatını destekleyen yazıcılar, filament değişim adımını doğru yönetmek için bu değerden faydalanabilir.** İstersen baskıya sonradan eklenen (post-processing) bir komutla `M600` kodu yerleştirip yazıcıda filament değişimi tetikleyebilirsin.
