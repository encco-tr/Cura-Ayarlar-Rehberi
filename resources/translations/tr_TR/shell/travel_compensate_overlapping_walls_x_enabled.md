İç Duvar Çakışmalarını Dengele (Compensate Inner Wall Overlaps)
====
İnce duvarlı parçalar basarken karşılıklı duvar sıraları birbirine çok yaklaşıp üst üste binebilir. Bu ayar, yalnızca iç duvarlardaki çakışmalarda çizgi genişliğini azaltarak fazla filament basılmasını engeller ve parçanın ölçüsünü korur.

![Ayar kapalıyken tüm çizgiler tam genişlikte basılır ve parça olması gerekenden kalın çıkar](../../../articles/images/travel_compensate_overlapping_walls_x_enabled_disabled.png)
![Ayar açıkken iç çizgilerin yarısı daraltılır ve daha ölçülü bir baskı elde edilir](../../../articles/images/travel_compensate_overlapping_walls_x_enabled_enabled.png)

Düzeltme yalnızca iç duvar sıralarına uygulanır. Akış değişimlerinden kaynaklanan izler dış yüzeyde görünmediği için dış görünüm bozulmaz; buna rağmen iç duvarlar dışarıyı daha az iteceğinden aşırı taşmayı azaltmada aynı derecede etkilidir.

Bu ayarı **açtığınızda**:
* Dış yüzeyi bozmadan parçanın ölçü hassasiyetini artırır.
* İç duvarlarda filament akışı sürekli değişeceği için bazı noktalarda eksik veya fazla akış oluşabilir.
* Akış çok fazla düşerse nozul düzenli basamayabilir ve boncuklanma görülebilir. Bunu önlemek için [Minimum Duvar Akışı (Minimum Wall Flow)](wall_min_flow.md) ayarını yükselterek en ince kısımları boş geçişe çevirebilirsiniz.

**Katman önizlemesinde çizgiler karışık görünse de gerçek baskıda çizgiler arası boşluk kalmaz; malzeme yan tarafa doğru yayılır ve nozul ani akış değişimlerini yumuşatır. Bu nedenle basılan parça ekranda göründüğünden daha düzgün çıkar.**
