Spagetti İç Dolgu (Spaghetti Infill)
====
Bu ayarı açtığında Cura, birden fazla katmanın iç dolgusunu tek tek basmak yerine üstteki bir katmanda tek seferde bolca plastik basarak aşağı salar. [İç Dolgu Katman Kalınlığı](../infill/infill_sparse_thickness.md) mantığının en uç halidir ve klasik sertlik yerine gevşek ya da döküm tarzı bir dolum amaçlar.

Standart filamentlerde günlük işler için pek kullanışlı değildir (ya normal dolgunun sağlamlığını istersin ya da hiç dolgu koymazsın), ancak iki özel kullanım alanı vardır:

Kullanım alanları
----
* **Esnek filamentlerle süngerimsi yumuşak parçalar:** Spagetti dolgu birbirine sıkıca tutunmayan gevşek halkalar oluşturur; böylece parça her yönden eşit şekilde yumuşak ve sıkılabilir olur. Dolguyu çok düşük tutarsan plastik tamamen tabana çöker; çizgi genişliği ve katman yüksekliğine göre [akış yoğunluğunu](spaghetti_flow.md) %30 ile %60 arasında tutmak iyi sonuç verir.
* **Kalıp içi döküm (Casting):** Yazıcında belirli bölgelere sıvı malzeme döken özel bir kafa varsa, modelin içini kontrollü şekilde doldurmak için bu özellikten faydalanabilirsin. Malzemenin donarken çekme veya genleşme oranına bağlı olarak [akış yoğunluğunu](spaghetti_flow.md) yaklaşık %100 yapmak gerekir.

Spagetti dolgu için değiştirmen gereken diğer ayarlar
----
* [İç dolgu baskı hızını](../speed/speed_infill.md) ciddi oranda düşür. Nozul aynı anda 10 katmanın plastiğini basacaksa hızı en az 8 kat azaltman gerekir.
* [İç dolgu katman kalınlığını](../infill/infill_sparse_thickness.md) normal katman yüksekliğinle aynı yap.
* Dolguyu basacak kafanın [baskı sıcaklığını](../material/material_print_temperature.md) biraz yükselt ki plastik hızlı akışa yetişecek kadar rahat eriyip aksın.
* Yapıyı rastgele dağıtmak için [katman birleşim izi hizalamasını](../shell/z_seam_type.md) rastgele (Random) olarak seç.

**Cura'nın katman önizlemesinde dolgu çok kalın çizgiler gibi görünür; çünkü Cura plastiğin o katmanda sabit kaldığını varsayar, oysa gerçek baskıda aşağı düşecektir.**

**Spagetti dolgu açıkken [dolgu çizgi genişliği](../resolution/infill_line_width.md) ayarı etkisiz kalır; genişlik, [dolgu çizgileri arası mesafe](../infill/infill_line_distance.md) ve [spagetti akışı](spaghetti_flow.md) ayarlarına göre otomatik ayarlanır.**
