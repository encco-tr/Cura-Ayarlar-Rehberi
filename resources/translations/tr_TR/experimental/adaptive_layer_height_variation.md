Değişken Katman Maksimum Sapma (Adaptive Layers Maximum Variation)
====
Değişken katman özelliğinin, seçtiğin normal [Katman Yüksekliği](../resolution/layer_height.md) değerinden en fazla ne kadar kalınlaşıp incelebileceğini sınırlar. Örneğin normal katman yüksekliğin `0.15 mm` ve sapma `0.1 mm` ise, Cura `0.05 mm` ile `0.25 mm` arasında katmanlar basar.

* **Aralığı çok dar tutarsan:** Katman kalınlığı normal değerine neredeyse yapışık kalır; değişken katman özelliği pek devreye giremez, süre veya kalite kazancı sağlayamazsın.
* **Aralığı çok geniş tutarsan:**
  * Katmanlar aşırı kalınlaştığında nozulun ve ısıtıcı bloğun plastiği eritme kapasitesi yetmeyebilir.
  * Katmanlar aşırı inceldiğinde ise filament akışı veya yazıcının Z ekseni hassasiyeti bu inceliği düzgün basmaya yetmez.
  * Bu yüzden aralığı yazıcının ve nozul çapının rahatça basabileceği mantıklı sınırda tutmalısın.
* **Alt sınır:** Aralığı ne kadar açarsan aç, katman kalınlığı asla `0.001 mm` altına inmez.
