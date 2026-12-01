Maksimum Boşta Hareket Çözünürlüğü (Maximum Travel Resolution)
====
Yazıcı plastik basmadan bir noktadan diğerine geçerken (boşta hareket) çok yüksek hızlara çıkar; bu yüzden anakartın komutları okuması daha da zorlaşır. Bu ayar, sadece boşta yapılan gezinti hareketlerinin sadeleştirme seviyesini baskı sırasındaki [maksimum çözünürlükten](meshfix_maximum_resolution.md) ayrı olarak ayarlamanızı sağlar.

Boşta giderken nozuldan plastik akmadığı için, hareket yolunun biraz köşeli veya sade olmasının baskı yüzeyine hiçbir görsel zararı yoktur. Bu nedenle buradaki değeri baskı çözünürlüğünden daha kaba (yüksek) tutmak her zaman daha mantıklıdır.

* **Değeri artırırsanız:** Boşta gezerken yazıcı işlemcisi minik kıvrımlarla uğraşmaz, kafa duraksamadan hızlı ve titreşimsiz ilerler. Baskı kalitesinde de bir kayıp yaşanmaz.
* **Ne zaman işe yarar?** Cura boşta giderken genelde dümdüz çizgi çeker; sadece modele çarpmamak için duvarların etrafından dolanması gerektiğinde çok noktalı yollar oluşturur. Dolayısıyla bu ayar asıl etkisini yalnızca [parça içinden gezme (Combing)](../travel/retraction_combing.md) açıkken gösterir.
