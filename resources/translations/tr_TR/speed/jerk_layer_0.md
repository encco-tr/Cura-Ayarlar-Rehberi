İlk Katman Köşe Dönüş Sertliği (Initial Layer Jerk)
====
Bu ayar, ilk katman basılırken nozulun köşelerden ne kadar hızlı döneceğini belirler. İlk katman için bu değeri üst katmanlardan bağımsız olarak ayarlayabilirsin.

Keskin köşelerden çok hızlı geçmek sadece baskı kafasını yatayda sarsmaz, tablayı da dikey yönde titreterek ilk katmanın tutunmasını bozar. Ayrıca ilk katmandaki keskin köşeler, parçanın büzülüp (warping) tabladan kalkmaya ilk başladığı noktalardır.

* **Azalttığında:** Nozul köşelerde daha temkinli yavaşlar. Filament akışı hemen kesilmediği için bu köşelere bir miktar ekstra plastik bırakılır; bu da köşelerin tablaya çok daha iyi yapışmasını sağlar, fakat baskı süresi biraz uzar.
* **Artırdığında:** İlk katman daha hızlı biter ancak tabladan kalkma ve tutunma sorunları yaşama riskin artar.

Baskının iç dolgu, alt yüzey, dış/iç duvar, destek ve temizleme kulesi gibi kısımları için ayrı köşe dönüş sertliği ayarları vardır. Ancak bu ayar ilk katmandaki tüm bu değerlerin üzerine yazar; yalnızca etek çizgisi ve tutunma kenarlığı ilk katmana özel olduğu için [Etek/Kenarlık Köşe Dönüş Sertliği](jerk_skirt_brim.md) ayarı bundan etkilenmez ve kendi değerini korur.
