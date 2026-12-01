Yasaklı Baskı Alanları (Disallowed Areas)
====
Bu ayar, baskı kafasının girmesinin yasak olduğu tabla bölgelerini tanımlar. Bu alanların üzerine ya da tutunma kenarlığı (Brim) gibi taşan çizgilerin çarpabileceği kadar yakınına model yerleştiremezsiniz.

![Baskı tablasındaki klipslerin çevresindeki gri yasaklı alanlar](../../../articles/images/machine_disallowed_areas.png)

Bu yasak bölgeler baskı kafasının fiziksel engellere çarpmasını önler. Örneğin tabladaki cam tutucu klipsler, nozul temizleme fırçası, kafa değiştirme yuvası veya baskı alanına doğru çıkıntı yapan bir kamera bu engeller arasında olabilir. Oralara çok yakın basarsanız kafa çarpar; en iyi ihtimalle [katman kayması (layer shift)](../troubleshooting/layer_shift.md) yaşarsınız, en kötü ihtimalle baskı kafasını veya çarptığı parçayı kırarsınız.

* **Tabladaki görünüm:** Yasaklı alanlar Cura'da baskı tablası üzerinde gri gölgeler halinde gösterilir. Etek çizgisi (Skirt) veya tutunma kenarlığının (Brim) çarpmaması için bu gölgeler kenarlara doğru biraz genişletilmiş olabilir. (Çoklu nozullu yazıcılarda nozul mesafe farkından doğan başka gri gölgeler de görebilirsiniz.)
* **Sadece nozul çarpıyorsa:** Eğer engele tüm baskı kafası değil de yalnızca aktif nozul çarpacaksa, benzer bir ayar olan [Nozul Yasaklı Alanları (Nozzle Disallowed Areas)](nozzle_disallowed_areas.md) kullanılabilir. Böylece kafa gövdesi o bölgenin üzerinden geçebilir ama nozul oraya inmez.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
