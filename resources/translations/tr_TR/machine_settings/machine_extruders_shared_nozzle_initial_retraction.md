Ortak Nozulda Başlangıç Geri Çekme Mesafesi (Shared Nozzle Initial Retraction)
====
Yazıcında [ekstrüderler aynı nozulu paylaşıyorsa](machine_extruders_share_nozzle.md), baskı başında beklemede olan diğer filamentlerin nozul ucundan ne kadar geride durduğunu bu ayarla girersin. Çünkü yazıcı boştayken filamentler, baskı sırasındaki [Nozul Değişimi Geri Çekme Mesafesi](../dual/switch_extruder_retraction_amount.md) değerinden daha uzağa park edilmiş olabilir.

![Baskı öncesi beklemedeki filamentin nozula olan uzaklığı](../../../articles/images/machine_extruders_shared_nozzle_initial_retraction.svg)

* **Neyi etkiler:** Cura, ilk ekstrüder değişimine geçip temizleme basmadan önce beklemedeki filamentin bu mesafe kadar ileri sürülüp tam nozul ucuna ulaşmasını sağlar.
* **Yanlış girilirse:** Değer az girilirse yeni filament nozula geç ulaşır ve ilk çizgiler boş çıkar; fazla girilirse filament ucunu zorlayabilir veya taşma yapabilir.
