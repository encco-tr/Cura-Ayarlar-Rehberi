Havada Kalan Duvar Açısı (Overhanging Wall Angle)
====
Hangi eğim açısından sonraki dış duvarların "havada kalan eğimli duvar" sayılacağını belirler; böylece bu riskli duvarlar [Havada Kalan Duvar Hızı](wall_overhang_speed_factor.md) ayarıyla farklı bir hızda basılabilir.

* **0° ve 90° uç değerleri:** `0°` seçersen tüm duvarlar eğimli duvar sayılır; `90°` seçersen hiçbiri sayılmaz. Ayrıca altında [destek](../support/support_enable.md) bulunan duvarlar da bu ayarın kapsamına girmez.
* **Desteksiz temiz eğimler için:** Destek atmaya değmeyecek kadar sınırda kalan sarkmalarda destekle zaman ve filament harcayıp yüzeyde iz bırakmak yerine, bu açıyı biraz düşük tutup [Destek Eğim Açısı](../support/support_angle.md) değerini yükseltebilirsin. Böylece eğim arttıkça destek atmadan önce yavaşlayarak kademeli bir geçiş elde edersin.
* **Destek açısından yüksek seçilirse:** Bu değer [Destek Eğim Açısı](../support/support_angle.md) değerinden büyük olursa, eğimli duvarların çoğu zaten destek üstüne bineceği için bu özelliğin etkisi büyük ölçüde kaybolur. Yine de destek kapalıyken ya da [Minimum Destek Alanı](../support/minimum_support_area.md) yüzünden destek atılmayan küçük yerlerde işe yaramaya devam eder.
