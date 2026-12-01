Dikey Çekme Telafisi Ölçekleme Oranı (Vertical Scaling Factor Shrinkage Compensation)
====
Parça soğurken dikey yönde oluşan hafif büzülmeyi telafi etmek için modeli dilimlemeden önce yalnızca Z ekseninde (yükseklik) otomatik olarak ölçekler.

* **Yatay kadar kritik midir:** Dikey yönde basılmış çizgiler olmadığı için iç gerilim çok daha azdır ve çekme neredeyse tamamen yatay eksenlerde gerçekleşir. Özellikle PLA gibi filamentlerde dikey büzülme ihmal edilecek kadar küçüktür.
* **Değer seçimi:** `%100` hiçbir ölçekleme uygulamaz. Polikarbonat (PC) gibi yüksek sıcaklık isteyen malzemelerde `%100`'ün biraz üzeri değerler işe yarayabilir; `%100`'ün altı ise soğurken genleşen köpük benzeri malzemeler içindir.
