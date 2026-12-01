X Sınır Anahtarı Pozitif Yönde (X Endstop in Positive Direction)
====
Bu ayar, yazıcıya X ekseninde sıfırlama (Homing) komutu verildiğinde baskı kafasının hangi yöne gideceğini bildirir. Kapalıyken X ekseni sınır anahtarının (endstop) tablanın başlangıç (`0` veya negatif) tarafında olduğu, açıldığında ise maksimum X tarafında olduğu varsayılır.

* **Kapalıysa:** Yazıcı X eksenini sıfırlarken kafayı en sola (`0` noktasına) doğru götürür.
* **Açıksa:** Yazıcı X eksenini sıfırlarken kafayı en sağa (maksimum X noktasına) doğru götürür.
* **Cura'da etkisi:** Cura bu ayarı doğrudan kullanmaz; yalnızca `.x3g` formatında çıktı alan X3GWriter eklentisi sıfırlama komutunu doğru yazabilmek için bu bilgiye ihtiyaç duyar.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
