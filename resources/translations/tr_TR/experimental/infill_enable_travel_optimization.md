İç Dolgu Boşta Gezinme Optimizasyonu (Infill Travel Optimization)
====
Bu ayar açıldığında Cura, iç dolgu çizgileri arasındaki boşta geçiş yollarını akıllıca kısaltarak baskı süresini biraz azaltır ve nozuldan plastik sızmasını hafifletir; ancak dilimleme (slicing) süresi uzar.

Normalde Cura bir iç dolgu çizgisini bitirince kuş uçuşu en yakın sonraki çizgiye geçer. Fakat karmaşık şekilli modellerde [parça içinden gezme (Combing)](../travel/retraction_combing.md) aktifse, nozul duvarlara çarpmamak için etraftan dolaşmak zorunda kalır ve o "en yakın" çizgi aslında çok uzun bir boşta gezinme yoluna dönüşür. Bu ayar açıldığında Cura dolambaçlı gerçek yolu hesaplar ve gerçekten en kısa olan geçişi seçer.

* **Açınca:** Özellikle girintili çıkıntılı modellerde gereksiz boşta gezinmeler ve ipliklenme/sızıntı azalır, baskı bir miktar hızlanır.
* **Riski:** Basit parçalarda dilimleme süresini pek etkilemez ama çok sayıda küçük detay içeren karmaşık modellerde (yani bu ayarın en çok işe yaradığı yerde) dilimleme süresi katlanarak uzayabilir.
