Duvar Çakışmalarını Dengele (Compensate Wall Overlaps)
====
İnce duvarlı parçalar basarken karşılıklı duvar sıraları birbirine çok yaklaşıp üst üste binebilir. Bu ayar, çakışan çizgilerden birinin genişliğini azaltarak aşırı plastik basılmasını önler ve parçanın gerçek ölçülerine daha yakın çıkmasını sağlar.

![Çizgi genişliğinin nerede daraltıldığını gösteren şema](../../../articles/images/travel_compensate_overlapping_walls_enabled_schematic.svg)
![Ayar kapalıyken tüm çizgiler tam genişlikte basılır ve parça olması gerekenden kalın çıkar](../../../articles/images/travel_compensate_overlapping_walls_enabled_disabled.png)
![Ayar açıkken çizgilerin yarısı daraltılır ve daha ölçülü bir baskı elde edilir](../../../articles/images/travel_compensate_overlapping_walls_enabled_enabled.png)

Çakışan duvar sırasının genişliği, üst üste binen alan kadar düşürülerek fazla filament akışı dengelenir.

Bu ayarı **açtığınızda**:
* Parçanın dış ölçüleri tasarıma daha sadık kalır, taşmalar azalır.
* Filament akışı çizgi boyunca sık sık değişeceği için yer yer eksik akış (boşluk) veya fazla akış görülebilir.
* Çok daralan yerlerde akış, nozul ve ekstrüderin sağlıklı basabileceği alt sınırın altına düşüp kesik kesik veya boncuklu bir akışa yol açabilir. Bunu azaltmak için en ince duvarları boş harekete çeviren [Minimum Duvar Akışı (Minimum Wall Flow)](wall_min_flow.md) ayarını kullanabilirsiniz (ölçü hassasiyetinden biraz ödün vererek).

**Katman önizleme ekranında bu ayar biraz dağınık görünebilir. Gerçek baskıda çizgiler arasında keskin sınırlar yoktur; fazla malzeme yanındaki duvar tarafından yana itilir ve nozul çok küçük akış değişimlerine o kadar hızlı tepki veremez. Bu yüzden gerçek baskı, önizlemede göründüğünden daha pürüzsüz çıkar.**
