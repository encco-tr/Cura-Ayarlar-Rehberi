Üst Üste Binen Dış Duvarları Dengele (Compensate Outer Wall Overlaps)
====
Çok ince parçalar basarken karşılıklı dış duvarlar birbirine çok yaklaşıp üst üste binebilir. İki duvar da normal genişliğinde basılırsa arada fazla plastik birikir ve parça şişer. Bu ayar, çakışan duvarlardan birinin genişliğini üst üste binen alan kadar azaltarak fazla akışı önler ve parçanın ölçüsünü korur.

![Çizgi genişliğinin nerede daraltıldığını gösteren şema](../../../articles/images/travel_compensate_overlapping_walls_enabled_schematic.svg)
![Tüm çizgiler tam genişlikte basıldığında parça olması gerekenden kalın çıkar](../../../articles/images/travel_compensate_overlapping_walls_enabled_disabled.png)
![Çizgilerin yarısı daraltıldığında baskı ölçüsü daha doğru olur](../../../articles/images/travel_compensate_overlapping_walls_enabled_enabled.png)

Diğer dış duvarla çakışan dış duvarın genişliği, üst üste binen miktar kadar kısılır. Böylece aynı noktaya iki kez plastik yığılması engellenir.

Ayar **açıldığında** değişenler:
* **Ölçü hassasiyeti düzelir:** İnce duvarlı parçalar fazla plastik yüzünden şişmez, tam ölçüsünde çıkar.
* **Akış dalgalanması riski:** Filament akış hızı sürekli değiştiği için bazı yerlerde eksik akış, bazı yerlerde fazla akış oluşabilir. Akış, nozul ve besleme mekanizmasının kararlı basabildiği alt sınırın altına düşerse çizgi kesik kesik veya boncuklu çıkar. Bunu azaltmak için [En Küçük Duvar Akışı (Minimum Wall Flow)](wall_min_flow.md) ayarını açabilirsin; bu ayar çok incelen duvarları boşta geçişe çevirir (ölçü hassasiyetinden biraz ödün vererek).

**Bu ayar katman önizlemesinde biraz karışık veya boşluklu görünebilir ama gerçek baskıda durum böyle değildir. Ekranda sadece G-code yolları çizilir; gerçekte ise eriyen plastik çakışan diğer duvar tarafından yana doğru itilir ve çizgiler arası sınır kalmaz. Ayrıca çok ufak akış düşüşlerine nozul hemen tepki veremeyeceği için gerçek baskı, önizlemede görünenden çok daha pürüzsüz çıkar.**
