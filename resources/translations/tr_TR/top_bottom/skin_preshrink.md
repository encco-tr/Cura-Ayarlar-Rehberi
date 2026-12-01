İnce Yüzey Kaldırma Genişliği (Skin Removal Width)
====
Bu ayar, modelin içindeki çok ince üst/alt yüzey şeritlerini iptal edip yerlerine iç dolgu basılmasını sağlar. Yalnızca yanında iç dolgu bulunan ince şeritleri kaldırır; parçanın en tepesindeki veya en tabanındaki ana yüzeyleri ne kadar ince olursa olsun silmez.

![Hiçbir yüzey şeridi kaldırılmadığında](../../../articles/images/skin_preshrink_original.png)
![İnce yüzey şeritleri kaldırıldığında](../../../articles/images/skin_preshrink_shrunk.png)

* **Süre ve filament tasarrufu:** Dikey duvarların hemen yanında gereksiz yere oluşan dar yüzey şeritlerini silerek baskı süresini ve harcanan plastiği azaltır. Çoğu baskıda 1 veya 2 çizgi genişliği kadar girmek faydalıdır.
* **Duvar-dolgu bağlantısı:** Yüzey şeridi basılamayacak kadar daraldığında Cura orayı boş bırakabilir ve iç dolgu duvara tutunamaz. [Duvar Arası Boşlukları Doldur](../shell/fill_perimeter_gaps.md) açıksa oralar daha yavaş basılan başka bir dolguyla kapanır. Bu ayarı en az [Üst/Alt Yüzey Çizgi Genişliği](../resolution/skin_line_width.md) kadar tutmak bu yavaşlığı ve boşluğu önler.
* **Çok artırılırsa risk:** Değeri gereğinden fazla yükseltirsen, özellikle ince çıkıntı ve basamaklarda üst/alt yüzeyde açıklıklar oluşup iç dolgu dışarıdan görünebilir.

![Bu yüzey parçaları kaldırıldığı için iç dolgu dışarıya açılır](../../../articles/images/skin_preshrink_problem.svg)
![Katman önizlemesinde de iç dolgunun göründüğü fark edilir](../../../articles/images/skin_preshrink_problem_screenshot.png)
