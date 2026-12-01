Dış Duvar Çizgi Genişliği (Outer Wall Line Width)
====
Parçanın en dışta görünen duvar çizgisinin genişliğini iç duvarlardan ayrı olarak ayarlar.

![Dış duvar çizgisi diğer çizgilerden çok daha kalın](../../../articles/images/wall_line_width_0.png)

* **Nozul çapının biraz altına düşürürsen:** Dış duvar çok daha sağlam tutar. Nozul biraz daha az filament bassa da ucu bir içteki duvarın üzerine hafifçe biner ve plastiği yana bastırarak dış duvarla iç duvarların birbirine iyice kaynamasını sağlar. Ayrıca çizgi inceldiği için küçük girinti ve çıkıntılara rahatça girer, yüzeydeki ince detaylar çok daha keskin çıkar.
* **Artırırsan (kalınlaştırırsan):** Aynı duvar kalınlığını daha az iç duvar sırasıyla yakalayacağın için baskı süresi kısalır. Ancak dış duvar iç duvarlara eskisi kadar sıkı kaynamayacağından parça sağlamlığı bir miktar azalır.

<!--if cura_version>=5.0-->İnce bölgelerde Cura çizgi genişliğini parçanın o noktadaki kalınlığına sığacak şekilde otomatik ayarlar; yani parça kalınlığının çizgi genişliğinin tam katı olmasına gerek yoktur. Keskin köşelerde genişliğin nerede değişeceğini [Duvar Geçiş Eşik Açısı (Wall Transitioning Threshold Angle)](../shell/wall_transition_angle.md), çizgilerin ne kadar daralıp genişleyebileceğini ise [Minimum Duvar Çizgi Genişliği (Minimum Wall Line Width)](../shell/min_wall_line_width.md) belirler.<!--endif-->

<!--if cura_version<5.0:
Çizgileri Parçaya Sığdırma
----
İnce parçalar basarken hem sağlamlık hem de ölçü doğruluğu için duvar çizgi genişliği ayarları büyük fark yaratır. Cura sadece tam duvar sıraları basar; bir sıra araya sığmazsa duvarlar arasında boşluk oluşur, bu da parçanın dayanımını ve ölçüsünü ciddi şekilde bozar.

[Duvarlar Arası Boşlukları Doldur (Fill Gaps Between Walls)](../shell/fill_perimeter_gaps.md) açıksa Cura bu aralıkları doldurmayı dener ama her geometride düzgün sonuç vermez ve baskıyı oldukça uzatır. İki duvar birbiriyle çakıştığında [Çakışan Duvarları Dengele (Compensate Wall Overlaps)](../shell/travel_compensate_overlapping_walls_enabled.md) özelliği ölçüyü tutturmak için genişliği azaltır; fakat oluşan akış dalgalanmaları baskı kalitesini ve sağlamlığı düşürür.

Kusursuz uyum için parça kalınlığının duvar çizgi genişliğinin tam katı olması en iyisidir. Duvar kalınlığını biliyorsan makul bir genişlikte kaç duvar sırası sığdıracağına karar verip çizgi genişliğini buna göre ayarlayabilirsin. [Dış Duvar Çizgi Genişliği (Outer Wall Line Width)](wall_line_width_0.md) ve [İç Duvar Çizgi Genişliği (Inner Wall Line Width)](wall_line_width_x.md) ayarlarını ayrı ayrı düzenleyebildiğin için her duvar tipinden kaç sıra basılacağını sayıp hesabı kolayca yapabilirsin.

Duvar çizgilerini parçaya tam oturtmak, biraz denemeyle baskı kaliteni hemen belli eden önemli bir 3D baskı ustalığıdır.-->
