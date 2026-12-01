Baskı Köşe Dönüş Sertliği (Print Jerk)
====
Bu ayar, nozulun baskı sırasında köşelerden ne kadar hızla döneceğini belirler. Yüksek değerlerde nozul köşeye yaklaşırken fazla yavaşlamaz ve daha sabit bir hızla ilerler, ancak sarsıntı da artar.

**3D yazıcıdaki "Jerk" kavramı, fizikteki ivme değişimi anlamındaki jerk ile aynı değildir.** Bu terimi Marlin yazılımı ortaya çıkarmıştır. Normalde nozulun yolu eksiksiz takip edebilmesi için her köşede hızını 0 mm/s'ye düşürmesi gerekir; fakat her köşede duraksamak orada plastik birikip topaklanmasına yol açar. Bunun yerine Marlin, nozulun köşelerde durmadan anlık olarak yön değiştirmesine izin verir. Köşede hızını kesmeden yapabildiği bu maksimum sıçrama miktarına "Jerk" denir.

Bu ayarı artırdığında hem olumlu hem olumsuz etkiler görürsün:
* **Baskı süresi kısalır:** Nozul köşelerde daha az yavaşladığı için baskı daha hızlı tamamlanır.
* **Köşe şişmeleri azalır:** Nozul köşede sürünür gibi yavaşlamadığı ve tek noktada beklemediği için nozul ucundan fazla plastik akıp topak yapmaz.
* **Titreşim ve dalgalanma artar:** Baskı kafası köşelerde çok sert yön değiştirdiği için yazıcı gövdesi sarsılır; bu da yüzeyde dalga izlerine (ringing) ve ölçü hatalarına yol açabilir.
* **Adım kaçırma riski:** Çok uç değerlere çıkarsan step motorlar köşelerde zorlanıp adım kaçırabilir ve baskıda katman kayması oluşabilir.
