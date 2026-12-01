Seyrek İç Dolguda Köprüleme Sınırı (Bridge Sparse Infill Max Density)
====
Çok düşük iç dolgu yoğunluğuyla baskı aldığında en üst yüzey iç dolgu boşluklarına doğru çöker; bu da [üst yüzeyde kabarma ve çökme izine](../troubleshooting/pillowing.md) ya da pürüzlü bir görünüme yol açar. Bu ayar, üst yüzeyde köprüleme tekniğinin yüzde kaç ve altındaki iç dolgu yoğunluklarında otomatik olarak devreye gireceğini belirler.

![Üst yüzey, seyrek iç dolgunun üzerinden köprüleme yaparak geçiyor](../../../articles/images/bridge_sparse_infill_max_density.png)

Tek bir değer üzerinden eşik olarak çalışması sayesinde, sen baskıdan baskıya iç dolgu yoğunluğunu değiştirsen bile profili kurcalamana gerek kalmadan düşük dolgularda köprüleme otomatik açılıp kapanır.

* **Ayar devredeyken (düşük iç dolguda):** Çok seyrek iç dolgunun üzerine atılan ilk üst katmanlar köprüleme sayesinde sarkmaz ve daha düzgün bir zemin oluşturur.
* **Dikkat edilmesi gereken risk:** Bu özelliği kullanıyorsan en üstteki son katmanların köprüleme olmadan yüzeyi tam kapatabilmesi için yeterli sayıda [üst katman](../top_bottom/top_layers.md) vermelisin. Özellikle daraltılmış [çizgi genişliğiyle](bridge_skin_material_flow_3.md) yapılan köprüleme yüzeyi tamamen mühürlemez; üst katman sayısı az kalırsa parçanın tepesinde delikler oluşur ve parça dayanıksız olur.
