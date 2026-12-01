Z Sınır Anahtarı Pozitif Yönde (Z Endstop in Positive Direction)
====
Bu ayar, yazıcıya Z ekseninde sıfırlama (Homing) komutu verildiğinde kafanın veya tablanın hangi yöne gideceğini bildirir. Kapalıyken Z ekseni sınır anahtarının (endstop) en altta (`0` noktasında), açıldığında ise en üstte (maksimum Z yüksekliğinde) olduğu varsayılır.

* **Kapalıysa:** Yazıcı Z eksenini sıfırlarken `0` noktasına (tabla ile nozulun buluştuğu konuma) doğru hareket eder.
* **Açıksa:** Yazıcı Z eksenini sıfırlarken maksimum Z yüksekliğine doğru hareket eder.
* **Cura'da etkisi:** Cura bu ayarı doğrudan kullanmaz; sadece `.x3g` çıktı üreten X3GWriter eklentisi sıfırlama komutunu doğru yazmak için bu bilgiyi kullanır.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
