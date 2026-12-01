Baskı Öncesi Akış X Konumu (Extruder Prime X Position)
====
Bazı yazıcılar baskıya başlamadan önce özel bir G-code komutu (`G280`) ile nozuldaki filament akışını önceden hazırlar. Bu ayar, [Baskı Öncesi Akış Y Konumu](extruder_prime_pos_y.md) ile birlikte bu işlemin yapılacağı X koordinatını belirler.

* **Koordinat farkı:** Buraya girilen değer yazıcının kendi G-code koordinat sistemine göredir; Cura'nın tablada parçaları dizdiğin koordinat sisteminden farklı çalışır.
* **Tablada uyarı alanı:** Cura bu akış işleminin yapılacağı noktayı tablada küçük bir daire ile işaretler. Çarpışma olmaması için bu dairenin üzerine parça yerleştirip baskı alamazsın.
