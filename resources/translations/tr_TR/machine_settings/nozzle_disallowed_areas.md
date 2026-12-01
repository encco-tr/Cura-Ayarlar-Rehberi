Nozulun Giremeyeceği Alanlar (Nozzle Disallowed Areas)
====
Bu ayar, aktif nozulun baskı tablası üzerinde girmesinin yasak olduğu bölgeleri tanımlar. Bu alanların üzerine veya tutunma kenarlığı (Brim) gibi eklentilerin taşacağı kadar yakınına model yerleştiremezsiniz.

![Tabladaki klipslerin etrafındaki yasaklı alanları gösteren gri bölgeler](../../../articles/images/machine_disallowed_areas.png)

- **Sadece aktif nozul içindir:** Diğer nozullar üzerinden geçecek olsa bile yasaklı bölgenin hemen yanına baskı alabilirsiniz. Bu yüzden asıl olarak kullanılmayan nozulları yukarı kaldıran veya park eden çoklu nozullu yazıcılarda işe yarar. Standart [Yasaklı Alanlar](machine_disallowed_areas.md) ayarının aksine, nozullar arası mesafeye göre yeri kaydırılmaz.
- **Çarpışmayı önler:** Tabladaki klips, etiket veya logo gibi çıkıntılara fazla yaklaşırsanız nozul bunlara çarpar. En iyi ihtimalle [katman kayması](../troubleshooting/layer_shift.md) yaşarsınız; en kötü ihtimalle nozula veya çarptığı parçaya zarar verirsiniz.
- **Tablada gri gölge olarak görünür:** Etek çizgisi (Skirt) ya da tutunma kenarlığı (Brim) gibi kısımların çarpmaması için bu gri gölgeler her yönden biraz genişletilebilir (nozullar arası mesafeye bağlı hareket sınırları da farklı gölgelerle gösterilir).

**Bu bir makine ayarı olduğu için ayarlar listesinde normalde görünmez.**
