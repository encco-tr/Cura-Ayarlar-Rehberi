Yüzey Genişletme İçin Minimum Genişlik (Minimum Skin Width for Expansion)
====
Modelin dik veya eğimli yan duvarlarında oluşan daracık üst ve alt yüzey şeritlerini genişletmek çoğu zaman zaman ve filament israfıdır. Bu ayar, yalnızca genişliği belirlediğin değerin üzerinde kalan yüzeylerin içe doğru genişletilmesini sağlar; böylece düz yüzeylerdeki çıkıntılar sağlamlaşırken geri kalan kısımlar baskıyı uzatmaz.

![0 mm seçildiğinde tüm yüzeyler genişletilir](../../../articles/images/max_skin_angle_for_expansion_90.png)
![0.8 mm seçildiğinde yalnızca geniş ve düz alanlar genişletilir](../../../articles/images/max_skin_angle_for_expansion_45.png)

* **Değeri artırırsan:** Dik duvarlardaki ince yüzey şeritleri elenir, sadece gerçekten geniş düz alanlar dış duvarlara daha sağlam tutunur; süre ve malzeme tasarrufu sağlarsın.
* **Bağlantılı ayar:** Bu değeri [Yüzey Genişletme İçin Maksimum Açı](max_skin_angle_for_expansion.md) üzerinden de kontrol edebilirsin. Açı ayarını değiştirdiğinde buradaki genişlik değeri de otomatik güncellenir; dilimleme sırasında Cura asıl olarak bu genişlik değerini kullanır.
