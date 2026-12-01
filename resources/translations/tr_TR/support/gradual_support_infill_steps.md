Kademeli Destek Basamak Sayısı (Gradual Support Infill Steps)
====
Kademeli destek, havada kalan eğimlerin altındaki kaliteyi bozmadan alt katmanlardaki destek yoğunluğunu düşürerek filamentten ve süreden tasarruf etmeni sağlar. Bu ayar, destek yoğunluğunun aşağı doğru kaç basamakta yarıya indirileceğini seçer.

Örneğin destek yoğunluğun %20 ise ve basamak sayısını 2 yaparsan, alt kısımlara indikçe yoğunluk önce %10'a, ardından %5'e düşer.

![Destek 3 basamakta daha düşük yoğunluğa iner](../../../articles/images/gradual_support_infill_step_height_1mm.png)

- **Artırdığında:** Yoğunluk daha fazla kez yarıya bölünür ve alt kısımlar iyice seyrekleşir. Ciddi anlamda zaman ve filament kazancı sağlar, ancak destek yapısı zayıflar.
- **Sağlamlık ve toparlanma:** Seyrelen basamaklarda bazı destek çizgileri havada kalabilir ama çoğu destek deseninde sonraki katmanlar kendini çabucak toparlar. [Kademeli Destek Basamak Yüksekliği](gradual_support_infill_step_height.md) ayarı da tam olarak sonraki basamağa geçmeden önce katmanlara kendini toparlayacak alan bırakmak içindir.
- **İpucu:** Bu ayarı en az bir [Destek Duvar Sırası](support_wall_count.md) ile birlikte kullanmak çok işe yarar; böylece destek çizgileri havada asılı kalmak yerine yan duvara tutunabilir.
