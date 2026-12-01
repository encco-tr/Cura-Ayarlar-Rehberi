Değişken Katman Basamak Genişliği (Adaptive Layers Topography Size)
====
Eğimli yüzeylerde üst üste gelen katmanların kenarları arasında yatayda en fazla ne kadar basamak aralığı kalacağını ayarlar. Kısacası eğimli yerlerdeki [basamaklanma (topografi) etkisinin](../troubleshooting/topography.md) ne kadar sık ya da seyrek olacağını belirler.

* **Değeri azaltırsan:** Kenarları birbirine yaklaştırmak için katmanlar genel olarak incelir. Üst ve alt eğimli yüzeyler çok daha pürüzsüz çıkar ama baskı süresi uzar.
* **Değeri artırırsan:** Basamak aralığı genişleyeceği için katmanlar kalınlaşır ve baskı hızlanır; ancak eğimli yerlerdeki katman izleri belirginleşir.
* **Aralık sınırı:** Ne ayarlarsan ayarla katman kalınlığı [Katman Yüksekliği](../resolution/layer_height.md) ve [Maksimum Sapma](adaptive_layer_height_variation.md) ile verdiğin sınırların dışına çıkmaz.

**Pratik ipucu:** Eğimli yüzeyleri pürüzsüzleştirmek için doğrudan bu ayarla oynamak yerine, önce ana Katman Yüksekliği'ni istediğin kaliteye çekip sıcaklık ve akış gibi diğer ayarları ona göre oturtman daha sağlıklıdır. Ardından Değişken Katman ile esneklik verip, bu ayarla sadece algoritmanın ince ya da kalın tarafa ne kadar yatkın olacağını hafifçe yönlendirebilirsin.
