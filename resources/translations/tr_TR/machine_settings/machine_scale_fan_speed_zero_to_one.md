Fan Hızını 0-1 Arasına Ölçekle (Scale Fan Speed To 0-1)
====
Cura, parça soğutma fanının hızını G-code'a normalde 0 ile 255 arasında bir sayı olarak yazar. Bu ayar açıldığında fan hızı 0 ile 1 arasında ondalıklı bir değer olarak yazılır.

Piyasadaki yazıcı yazılımlarına göre üç farklı durum vardır:

* **Çoğu yazıcı (sadece 0-255 kabul edenler):** Bu ayarı **kapalı** tut. Açarsan gönderilen 0-1 arası değerler çok düşük algılanır ve fan neredeyse hiç dönmez.
* **RepRapFirmware gibi bazı yazılımlar (0-255 kabul edip 1 ve altını 0-1 sananlar):** Bu ayarı **açık** tut. Kapalı kalırsa Cura %0,4 hız (1/255) istediğinde yazıcı bunu %100 tam hız sanıp fanı son devirde çalıştırabilir.
* **Yalnızca 0-1 aralığını kabul eden yazıcılar:** Bu ayarı **açık** tut. Kapalı bırakırsan fan ara hızlarda çalışamaz; ya tamamen durur ya da tam güç döner.
