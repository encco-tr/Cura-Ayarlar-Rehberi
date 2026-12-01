Malzeme Sıcaklıklarını Otomatik Ekle (Include Material Temperatures)
====
Cura'nın dilimleme sırasında [başlangıç G-kodunun](machine_start_gcode.md) en başına nozul ısıtma komutlarını otomatik olarak ekleyip eklemeyeceğini ayarlar.

* **Nasıl çalışır:** Başlangıç G-kodundaki işlemlerden önce nozulun çalışma sıcaklığına ulaşması gerektiği için Cura bu ayarı dilimleme başlangıcında kendisi otomatik yönetir.
* **Ne zaman devre dışı kalır:** [Başlangıç G-kodunun](machine_start_gcode.md) içine nozul sıcaklığına atıf yapan herhangi bir değişken eklersen, Cura otomatik ısıtma komutlarını eklemeyi bırakır ve ısıtma sırasını senin koduna devreder.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez; Cura dilimleme sırasında kendisi güncellediği için elle değiştirmenin bir etkisi olmaz.**
