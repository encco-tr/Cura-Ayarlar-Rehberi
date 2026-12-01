Tek Yönlü Üst/Alt Yüzey Sırası (Monotonic Top/Bottom Order)
====
Normalde Cura, en az boş gezme yapacak şekilde yüzey çizgilerini karışık sırayla basar; bu ayarı açtığında ise yan yana gelen çizgiler her zaman aynı yönde üst üste binecek sırayla basılır. Amaç, yüzeydeki parlama farklarını yok edip tek parça gibi duran pürüzsüz bir üst yüzey elde etmektir.

![Tek yönlü sıra kapalıyken karışık basım](../../../articles/images/skin_monotonic_disabled.gif)
![Tek yönlü sıra açıkken hep sağ alt köşeden başlayarak basım](../../../articles/images/skin_monotonic_enabled.gif)

* **Görünüm (asıl fark):** Basılan plastik çizgiler tam dikdörtgen olmadığı için yanındaki çizgiye hafifçe biner ve ince bir eğim oluşturur. Karışık sırayla basıldığında ışık farklı bölgelerden farklı yansır ve yüzey yamalı görünür; bu ayar açılınca tüm yüzey ışığı aynı yönde yansıtır.
* **Baskı süresi:** Nozulun boşta gezme mesafesi çok az artar ama süreye etkisi neredeyse hissedilmez.
* **Sağlamlık:** Mekanik dayanıklılığa bir artısı yoktur, tamamen görsel kalite içindir.
* **İpucu:** Daha temiz bir yüzey için [Parça İçinden Gezme (Combing Mode)](../travel/retraction_combing.md) ayarını yüzeye değmeyecek şekilde ayarlayabilir ve [Z Zıplaması (Z Hops)](../travel/retraction_hop.md) açabilirsin. Eğer [en üst yüzeyi sıcak nozulla ütüleme (Ironing)](ironing_enabled.md) kullanıyorsan bu ayara gerek kalmaz; onun kendi [tek yönlü ütüleme ayarı](ironing_monotonic.md) vardır.

![Çizgiler düzensiz sırayla basıldığında yüzeydeki parlama farklı olur](../../../articles/images/skin_monotonic_disabled.jpg)
![Tek yönlü sıra ile parlama her yerde aynı görünür](../../../articles/images/skin_monotonic_enabled.jpg)
