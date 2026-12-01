Y Sınır Anahtarı Pozitif Yönde (Y Endstop in Positive Direction)
====
Bu ayar, yazıcıya Y ekseninde sıfırlama (Homing) komutu verildiğinde kafanın veya tablanın hangi yöne hareket edeceğini bildirir. Kapalıyken Y ekseni sınır anahtarının (endstop) başlangıç (`0` veya negatif) tarafında olduğu, açıldığında ise maksimum Y tarafında olduğu varsayılır.

* **Kapalıysa:** Yazıcı Y eksenini sıfırlarken `0` noktasına doğru hareket eder.
* **Açıksa:** Yazıcı Y eksenini sıfırlarken maksimum Y koordinatına doğru hareket eder.
* **Cura'da etkisi:** Cura bu ayarı doğrudan kullanmaz; yalnızca `.x3g` dosyası üreten X3GWriter eklentisi sıfırlama komutunu doğru oluşturmak için bu ayardan yararlanır.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
