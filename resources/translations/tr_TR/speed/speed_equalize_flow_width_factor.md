Akış Eşitleme Oranı (Flow Equalization Ratio)
====
Yazıcının çizgi kalınlığını değiştirirken filament itme hızını mı yoksa kafa hareket hızını mı kullanacağını yüzde olarak belirler.

3D yazıcılarda itici motorun hızını değiştirdiğinde bunun nozul ucundaki plastik akışına yansıması zaman alır. Tepki gelene kadar nozul çoktan birkaç milimetre ilerlemiş olur; Bowden (uzun PTFE borulu) yazıcılarda bu gecikme daha da büyüktür. Oysa yazıcı kafası çok daha hızlı ivmelenebilir: akış sabitken kafa hızlanırsa aynı plastik uzayıp incelir, yavaşlarsa birikip kalınlaşır.

Bu ayar bir orandır: **%0** yaparsan kalınlığı sadece filament akışıyla değiştirir; **%100** yaparsan akışı sabit tutup kalınlığı tamamen hareket hızıyla ayarlar; aradaki değerlerde ikisini karıştırır. %100'ün üzerine bile çıkabilir (kalın çizgi basmak için akışı biraz kısarken hızı çok daha fazla düşürür).

* **%100'e yaklaştırırsan:**
  * Çizgi kalınlığı daha tutarlı olur, parçanın ölçü hassasiyeti artar.
  * Filament akışı sabit kaldığı için baskı daha sorunsuz ilerler (özellikle hassas/özel filamentlerde işe yarar).
  * Bazı yerlerde kafa hızlandığı için yüzeyde titreşim izi (ringing) artabilir.

Bu ayar sadece ince duvarlara veya keskin köşelere çizgi sığdırırken yapılan kalınlık değişimlerinde çalışır. İç dolgu ile dış duvar arasındaki farklı çizgi genişliklerini, köprülemeyi (bridging) veya ütülemeyi (ironing) etkilemez. Yazıcında Linear Advance / Pressure Advance özelliği açıksa bu ayarı %100 yapsan bile kullanmaya devam etmelisin.
