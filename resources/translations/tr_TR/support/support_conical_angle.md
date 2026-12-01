Konik Destek Açısı (Conical Support Angle)
====
Bu ayar, konik destek duvarlarının tabana doğru hangi açıyla daralacağını veya genişleyeceğini belirler. Desteğin sağlamlığı ile harcanacak filament ve süre arasındaki dengeyi doğrudan bu açı kurar.

![30 derecelik açı](../../../articles/images/support_conical_enabled.png)
![10 derecelik açı](../../../articles/images/support_conical_angle_10.png)
![Tabanı genişleten -10 derecelik açı](../../../articles/images/support_conical_angle_neg10.png)

* **Pozitif büyük açılar kullandığınızda:** Destekler aşağı doğru indikçe hızla incelir. Büyük ve yoğun destek gerektiren parçalarda harcanan destek filamentinin neredeyse yarısından tasarruf sağlar ve baskı süresini ciddi oranda kısaltır. Ancak alt kısım aşırı incelirse destek devrilebilir; bunu önlemek için [en düşük genişlik](support_conical_min_width.md) değerini artırabilirsiniz.
* **Eksi (negatif) açılar kullandığınızda:** Destekler yanardağ gibi tabana doğru genişler. Modelin üst kısımlarındaki küçük çıkıntıları tutan uzun ve ince [destek kulelerinin](support_use_towers.md) devrilmesini önlemek için birebirdir; genellikle `-5°` civarı yeterli sağlamlığı verir.
* **Sızdırma ve süre etkisi:** Eksi açıda destek daha fazla filament ve zaman harcar. Kullandığınız filament boşta gezerken çok sızdırma ve topaklanma yapıyorsa, nozulun çarpıp devirmemesi için daha büyük bir eksi açı vermeniz gerekebilir.
