Destek Oluştur (Generate Support)
====
Plastik eriterek basan 3D yazıcılarda, altında önceki katmandan bir parça olmayan ve havada kalan kısımlar yerçekimi ile nozul basıncı yüzünden aşağı sarkar. Bu ayarı açtığınızda Cura, havada kalan çıkıntıları alttan tutacak ve baskı bitince kırılıp atılacak geçici destek yapıları oluşturur.

Cura bu ayarı varsayılan olarak kapalı tutar; ancak desteksiz basıldığında sarkma riski gördüğü yüzeyleri hazırlama ekranında kırmızıyla işaretler.

![Desteğe ihtiyaç duyan yerlerin kırmızı gösterilmesi](../../../articles/images/support_enable_prepare_mode.png)
![Baskı sırasında modeli tutan camgöbeği destek yapısı](../../../articles/images/support_enable.png)

* **Açtığınızda:** Aşağı bakan ve havada kalan parçaların sarkmadan düzgün basılmasını sağlar. Ancak baskı süresini ve filament tüketimini ciddi oranda artırır; baskı sonrası destekleri kırıp temizlemek gerekir ve temas noktalarında yüzey izi kalabilir.
* **Kapattığınızda:** Süre ve malzemeden tasarruf edilir, parça yüzeyi temiz kalır; fakat havada kalan eğimlerde (overhang) sarkma ve bozulma yaşanır.

Desteksiz basabilmek için tasarım ipuçları
----

Mecbur kalmadıkça destek kullanmadan baskı almak en temiz sonucu verir. Modelinizi tasarlarken veya yerleştirirken şu yöntemlerle destek ihtiyacını ortadan kaldırabilirsiniz:
* Modeli, tabladan yüksekte havada duran düz yüzey kalmayacak şekilde çevirerek tablaya oturtun.
* Havada kalan eğim ve çıkıntıları (overhang) mümkün olduğunca az tasarlayın.
* Tablanın hemen biraz üzerinde duran bir yüzey varsa doğrudan tablaya kadar indirin.
* Küçük çıkıntıların altına 45 derecelik eğimli pah ekleyerek çıkıntıyı modelin kendi gövdesine bağlayın.
* İki tarafı da destekli geniş boşluklarda köprüleme (bridging) kullanın; Cura alt yüzey çizgilerini iki uç arasında düz çeker ve nozul plastiği gergin tutarak sarkmadan donmasını sağlar.
* Havada kalan bir bölgede boşluk veya delik varsa, tabanına tek katman kalınlığında geçici bir köprü katmanı ekleyin; üstteki duvarlar bunun üzerine düzgünce basılır, baskı bitince o ince tek katmanı maket bıçağıyla kolayca kesip açabilirsiniz.
