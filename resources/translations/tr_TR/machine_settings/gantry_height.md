Kafa Taşıyıcı Ray Yüksekliği (Gantry Height)
====
Bu ayar, baskı tablası ile baskı kafasının asılı durduğu taşıyıcı ray (gantry) sistemi arasındaki yüksekliği gösterir. Parçaları [tek seferde bir parça](../blackmagic/print_sequence.md) modunda basarken, taşıyıcı rayın önceden basılmış modellere çarpmaması için bu yükseklik üst sınır kabul edilir.

![Baskı kafası ve taşıyıcı ray ölçüleri](../../../articles/images/head_dimensions.svg)

Çoğu 3D yazıcıda baskı kafası bir veya iki yatay çubuk/ray üzerinde hareket eder. Cura bu rayın şeklini (çapraz iki mil, tek taraftan gelen kol veya tek yatay eksen) ayrı ayrı modellemez; hepsini tek bir düz tavan yüksekliği gibi görür.

* **Çoklu parça basarken:** "Tek seferde bir parça" modunu seçtiğinizde Cura, yazıcının izin verilen maksimum baskı yüksekliğini bu ray yüksekliğine indirir. Böylece basılan hiçbir parça rayın altında kalıp çarpışmaya yol açmaz.
* **Tek parça basarken istisna:** Tablada yalnızca tek bir model varsa, çarpılacak başka bir parça olmayacağı için bu yükseklik sınırını aşan uzun modeller basabilirsiniz.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez. Ray yüksekliğini Tercihler (Preferences) menüsündeki ekli yazıcılar listesinden "Yazıcı Ayarları" (Printer Settings) penceresini açarak değiştirebilirsiniz.**
