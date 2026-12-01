İç Duvar Çizgi Kalınlığı (Inner Wall(s) Line Width)
====
En dışta kalan duvar hariç, iç kısımdaki duvar sıralarının ne kadar kalın basılacağını buradan ayrı ayrı ayarlayabilirsin.

![İç duvar çizgileri diğer çizgilere göre çok daha kalın basılmış](../../../articles/images/wall_line_width_x.png)

* **Kalınlığı azaltınca (örneğin nozul çapından biraz dar yapınca):** Parça çok daha sağlam olur. Nozul biraz daha az plastik bassa da çizgi yolları yanındaki duvarlarla hafifçe iç içe geçer; önceki duvar eriyik plastiği kenara doğru sıkıştırdığı için duvar sıraları birbirine çok daha iyi kaynar.
* **Kalınlığı artırınca:** Baskı süresi kısalır çünkü aynı dayanıklılığı yakalamak için daha az duvar sırası yeterli olur. Ancak yan yana gelen duvarlar birbirine eskisi kadar sıkı kaynaşmayacağı için sağlamlık bir miktar düşebilir.

<!--if cura_version>=5.0-->İnce bölgelerde çizgi kalınlığı parçanın o noktadaki genişliğine göre otomatik ayarlanır; yani parça kalınlığının çizgi kalınlığının tam katı olmasına uğraşmana gerek kalmaz. Keskin köşelerde çizgi kalınlığının nerede otomatik değişeceğini [Duvar Geçiş Eşik Açısı](../shell/wall_transition_angle.md), çizginin en fazla ne kadar daralıp genişleyebileceğini ise [Minimum Duvar Çizgi Kalınlığı](../shell/min_wall_line_width.md) belirler.<!--endif-->

<!--if cura_version<5.0:
Çizgileri parçaya tam sığdırmak
----
İnce duvarlı parçalarda çizgi kalınlığını doğru ayarlamak hem ölçü doğruluğu hem de sağlamlık için kritik önem taşır. Cura her zaman tam duvar sırası çizer; eğer bir sıra araya sığmazsa duvarların ortasında boşluk kalır, bu da parçayı hem zayıflatır hem de ölçüsünü bozar.

[Duvarlar Arası Boşlukları Doldur](../shell/fill_perimeter_gaps.md) açıksa Cura bu aralıkları doldurmaya çalışır ama bu yöntem her şekilde düzgün sonuç vermez ve baskıyı epey uzatır. İki duvar üst üste bindiğinde ise [Duvar Çakışmalarını Dengele](../shell/travel_compensate_overlapping_walls_enabled.md) ayarı ölçüyü korumak için akışı kısar; fakat ani akış değişimleri baskı kalitesini ve sağlamlığını düşürebilir.

En temiz sonuç için parçanın et kalınlığı, duvar çizgi kalınlığının tam katı olmalıdır. Parçanın kalınlığını biliyorsan [Dış Duvar Çizgi Kalınlığı](wall_line_width_0.md) ve [İç Duvar Çizgi Kalınlığı](wall_line_width_x.md) ayarlarını ayrı ayrı düzenleyip kaç sıra duvar basılacağını hesaplayarak çizgileri tam oturtabilirsin. Biraz pratik gerektirir ama ince parçalarda kusursuz baskı almanın en iyi yoludur.-->
