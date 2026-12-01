Katman Basamaklanması / Harita İzi (Topography)
====
Eğimli üst ve alt yüzeyler az sayıda ve kalın katmanla basıldığında, katman çizgilerinin arası açılır ve yüzey merdiven basamağı gibi görünür. Bu görünüm [topoğrafik haritalardaki](https://en.wikipedia.org/wiki/Topographic_maps) yükselti eğrilerine benzediği için bu adla anılır.

![Katman kenarlarının yüzeyde basamak gibi belirgin görünmesi](../../../articles/images/topography.jpg)

Bu durum 3D baskıda çok yaygındır ve bir parçanın 3D yazıcıdan çıktığını ilk bakışta ele veren en belirgin izdir. Tamamen azaltmak veya yumuşatmak mümkündür; ancak bunun karşılığında baskı süresi belirgin şekilde uzar.

Katman yüksekliğiyle çözme
----
Basamaklanma katman sınırları arasındaki mesafe büyük olduğu için oluşur. Bunu azaltmak için şu iki yoldan birini kullanabilirsiniz:

* **[Katman yüksekliğini (Layer Height)](../resolution/layer_height.md) düşürün:** Dikeydeki adım küçüldükçe yataydaki basamaklar da daralır ve eğimli yüzeyler çok daha pürüzsüz çıkar. *Dezavantajı:* Tüm baskı süresi ciddi oranda uzar.
* **[Uyarlanabilir Katman Yüksekliği (Adaptive Layer Height)](../experimental/adaptive_layer_height_enabled.md) kullanın:** Katmanları tüm modelde değil, sadece yataya yakın tatlı eğimli bölgelerde inceltir. Baskı süresini neredeyse hiç uzatmadan basamaklanmayı büyük ölçüde azaltır. *Dezavantajı:* Baskı ayarlarının çoğu katman yüksekliğine bağlı olduğu için ince ayar tutturmak biraz daha zorlaşabilir.

Modelin duruşunu değiştirme
----
* **Modeli yatırma veya döndürme:** Parçayı baskı tablasında yataya yakın eğim kalmayacak şekilde farklı bir açıyla yerleştirebilirsiniz. *Dezavantajı:* Genellikle çok daha fazla destek (support) gerektirir, bu da baskı süresini ve harcanan filamenti artırır; ayrıca havada kalan kısımların yüzeyi eskisi kadar temiz çıkmayabilir.
