Duvar Çizgi Genişliği (Wall Line Width)
====
Parçanın dış ve iç duvarlarını oluşturan çizgilerin genişliğini baskının geri kalanından ayrı olarak ayarlar.

![Duvar çizgileri diğer çizgilerden çok daha kalın](../../../articles/images/wall_line_width.png)

* **Nozul çapının biraz altına düşürürsen:** Duvarlar çok daha sağlam olur. Nozul biraz daha az filament bassa da ucu yanındaki duvar sırasının üzerine hafifçe biner ve plastiği yana doğru sıkıştırır; böylece duvar sıraları birbirine çok daha iyi kaynar. Ayrıca ince detaylar daha net çıkar (bu konuda özellikle [Dış Duvar Çizgi Genişliği (Outer Wall Line Width)](wall_line_width_0.md) kritik rol oynar).
* **Artırırsan (kalınlaştırırsan):** Aynı et kalınlığına daha az duvar sırasıyla ulaşacağın için baskı süresi kısalır. Ancak yan yana duran duvar sıraları birbirine eskisi kadar sıkı kaynamayacağından parçanın dayanımı bir miktar düşer.

<!--if cura_version>=5.0-->İnce bölgelerde Cura duvar genişliğini parçanın o noktadaki kalınlığına göre otomatik ayarlar; yani model kalınlığının çizgi genişliğinin tam katı olması gerekmez. Keskin köşelerde genişliğin nerede değişmeye başlayacağını [Duvar Geçiş Eşik Açısı (Wall Transitioning Threshold Angle)](../shell/wall_transition_angle.md), çizgilerin ne kadar incelip kalınlaşabileceğini ise [Minimum Duvar Çizgi Genişliği (Minimum Wall Line Width)](../shell/min_wall_line_width.md) belirler.<!--endif-->

<!--if cura_version<5.0:
Çizgileri Parçaya Sığdırma
----
İnce parçalar basarken doğru ölçü ve yüksek sağlamlık almak için duvar çizgi genişliğini ayarlamak çok işe yarar. Cura yalnızca tam duvar sıraları basar; bir duvar sırası araya sığmazsa duvarların arasında boşluk kalır, bu da parçayı hem zayıflatır hem de ölçüyü bozar.

[Duvarlar Arası Boşlukları Doldur (Fill Gaps Between Walls)](../shell/fill_perimeter_gaps.md) açıksa Cura bu boşlukları doldurmaya çalışır ama karmaşık şekillerde temiz sonuç vermez ve baskıyı epey uzatır. İki duvar üst üste bindiğinde [Çakışan Duvarları Dengele (Compensate Wall Overlaps)](../shell/travel_compensate_overlapping_walls_enabled.md) ayarı ölçüyü korumak için çizgi genişliğini kısar; fakat bu da ani akış değişimleri yaratıp baskı kalitesini ve sağlamlığı düşürür.

En iyi sonuç için parçanın et kalınlığının, duvar çizgi genişliğinin tam katı olması idealdir. İnce basacağın duvarın kalınlığını biliyorsan kaç duvar sırası sığdırmak istediğine bakıp duvar çizgi genişliğini ona göre ufakça ayarlayabilirsin. [Dış Duvar Çizgi Genişliği (Outer Wall Line Width)](wall_line_width_0.md) ve [İç Duvar Çizgi Genişliği (Inner Wall Line Width)](wall_line_width_x.md) ayarlarını ayrı ayrı değiştirebileceğini unutma; toplamda kaçar sıra dış ve iç duvar basılacağını sayarak ince ayar yapabilirsin.

Duvar çizgilerini parçaya tam oturtmak, biraz pratikle baskı kaliteni hemen üst seviyeye taşıyan usta işi bir tekniktir.-->
