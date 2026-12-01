En Küçük Şekil Çevresi (Minimum Polygon Circumference)
====
Nozulun fiziksel olarak düzgün basamayacağı kadar ufak detayları dilimleme sırasında otomatik olarak eler. Her katmandaki şekillerin çevre uzunluğunu ölçer ve bu değerin altında kalan minik parçaları hiç basmaz.

* **Artırırsanız:** Daha büyük detaylar da elenir. Gereksiz gezinme hareketleri azaldığı için dilimleme ve baskı süresi biraz kısalır, ancak modeldeki ince ayrıntıları kaybedebilirsiniz.
* **Azaltırsanız:** Çok küçük detaylar bile basılmaya çalışılır. Özellikle [İnce Duvarları Bas](../shell/fill_outline_gaps.md) ayarı açıkken [Dış Duvar Çizgi Genişliği](../resolution/wall_line_width_0.md) değerinden küçük kısımları çıkarmak istiyorsanız bu değeri düşürebilirsiniz; ancak nozul çapından küçük detaylar baskıda düzgün çıkmayabilir.
