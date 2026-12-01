Malzeme Kimliği (Material GUID)
====
Yazıcıya takılı filament makarasını üreticisi, türü ve rengiyle birlikte benzersiz şekilde tanıyan kimlik kodudur.

* **Ne işe yarar:** Aynı üründen alınan her makara aynı GUID kodunu taşır (bir online mağazadaki belirli bir marka/renk ürün kodu gibi düşünebilirsin). Cura bu kodu iki amaçla kullanır:
  * **Yazıcıyla eşitleme:** Ağ veya internet üzerinden Cura'ya bağlı bir Ultimaker yazıcı varsa, makine takılı filamentlerin GUID kodlarını Cura'ya gönderir; Cura da bunları profillerle eşleştirip doğru ayarları önüne getirir.
  * **Kalite profillerini filtreleme:** Normalde bir malzeme türü (örneğin PLA) seçtiğinde tüm genel PLA kalite profilleri listelenir. Ancak elindeki filamentin GUID koduna özel hazırlanmış bir kalite profili varsa, Cura genel profilleri gizleyip sadece o filamente özel ayarlanmış profilleri gösterir.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
