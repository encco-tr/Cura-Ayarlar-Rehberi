Yıldırım Dolgu Destek Açısı (Lightning Infill Support Angle)
====
Yıldırım (Lightning) iç dolgu sadece üst yüzeyi içeriden desteklemek için vardır. Bu ana ayar hem desteklenecek yüzeylerin hem de dolgunun kendi dallarının maksimum eğim açısını tek yerden yönetir; düşürdükçe daha fazla, artırdıkça daha az iç dolgu basılır.

Üst yüzeyin eğimini, dal uçlarının açısını ve gövdenin düzleşme açısını ayrı ayrı ince ayarlamak istersen sırasıyla [Yıldırım Dolgu Eğim Açısı](lightning_infill_overhang_angle.md), [Yıldırım Dolgu Dal Açısı](lightning_infill_prune_angle.md) ve [Yıldırım Dolgu Düzleştirme Açısı](lightning_infill_straightening_angle.md) ayarlarını kullanabilirsin.

![Düşük eğim açısında çok daha fazla destek örülür](../../../articles/images/lightning_infill_support_angle_30.png)
![Yüksek eğim açısında dik eğimlere izin verilir](../../../articles/images/lightning_infill_support_angle_60.png)

Açıyı artırdığında:
* **Tasarruf:** Harcanan filament ve baskı süresi ciddi oranda düşer.
* **Sarkma riski:** İçeride sarkmalar artar. Dışarıdan hemen fark edilmese de [Üst Kalınlık](../top_bottom/top_thickness.md) yetersiz kalırsa [üst yüzeyde kabarma / çökme izi](../troubleshooting/pillowing.md) oluşabilir.
* **Başlangıç noktası:** İçeride daha dik eğimlere izin verildiği için dolgu, yan duvarların daha yukarısından tutunmaya başlayabilir.
