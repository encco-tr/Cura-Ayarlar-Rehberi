Desteği Parçalara Böl (Break Up Support In Chunks)
====
Zikzak destek [deseni](../support/support_pattern.md) kullanıldığında, bu ayar geniş destek bloklarını aradaki bağlantı çizgilerini atlayarak kolay kırılabilen küçük parçalara böler.

![Her 8 çizgide bir bağlantı atlanarak destek parçalara bölünür](../../../articles/images/support_skip_some_zags.png)

* **Açınca ne değişir:** Geniş zikzak desteği tek seferde ezerek sökmek zordur; bu ayar sayesinde desteği parça parça kırıp çıkarmak çok kolaylaşır.
* **Dikkat (Sökme zahmeti):** Destek zaten kolayca çıkıyorsa, tüm desteği tek parça halinde çekip almak yerine her parçayı tek tek koparmak daha fazla iş çıkarabilir.
* **Devrilme riski:** Desteğin sağlamlığı bir miktar düşer. Özellikle [parça boyutu](support_skip_zag_per_mm.md) çok küçük yapılırsa destek baskı sırasında devrilebilir; bu da ipliklenmeye ve havada kalan eğimlerin (sarkmaların) bozuk çıkmasına neden olur.
* **Uyumsuzluk:** [Destek Duvar Sayısı](../support/support_wall_count.md) ayarıyla pek anlaşamaz; desteğin etrafına basılan dış duvar bu parçaları yeniden birbirine bağlayıp kırmayı zorlaştırır.
