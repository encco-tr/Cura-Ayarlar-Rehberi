Çekme Telafisi Ölçekleme Oranı (Scaling Factor Shrinkage Compensation)
====
<!--if cura_version >= 4.8-->Parça oda sıcaklığına soğurken oluşan büzülmeyi (çekmeyi) telafi etmek için modeli dilimlemeden önce X, Y ve Z eksenlerinde aynı oranda otomatik olarak büyütür veya küçültür. Böylece baskı soğuduğunda parçanın ölçüleri orijinal modele daha yakın çıkar.

* **Sahne ve yerleşim:** Tüm tabla sahnesi merkezden ölçeklenir; birden fazla parça basıyorsan hepsi aynı merkezden ölçeklendiği için parçaları birbirine yakın koysan bile baskıda iç içe girmezler. Çarpışma sınırları da buna göre güncellenir; böylece parçanın temizleme kulesine ya da tabla mandallarına çarpmasını önlersin.
* **Değer seçimi:** `%100` ölçekleme yapmaz. ABS veya polipropilen (PP) gibi mühendislik filamentlerinde `%100`'ün biraz üzeri uygun olur; `%100`'ün altı ise köpük benzeri, soğurken genleşen malzemeler içindir.
* **Önemli detay:** Malzemenin sadece teorik çekme verisine bakmak yetmez; basım sırasında uzayarak serilen plastik çizgileri kendi doğrultusunda daha çok çeker. Bu ayar tüm eksenleri eşit ölçeklediği için parçada en kritik olan ölçü yönünü baz almalısın; o yönde çok sayıda uzun düz çizgi varsa oranı biraz daha yüksek tutmak gerekir.
* **Uyarı:** Oranı `%100.5`'in üzerine çıkarıp büyük bir parça basıyorsan Cura [köşelerden kalkma (warping)](../troubleshooting/warping.md) riski için uyarı verir.<!--endif-->

<!--if cura_version < 4.8:Bu ayar sadece bilgi amaçlıdır; Cura'ya malzemenin baskı sıcaklığından oda sıcaklığına inerken ne kadar çektiğini bildirir.

Şu anda dilimleme hesabında doğrudan kullanılmaz; yalnızca çekme oranı %0.5'in üzerindeyken büyük parça basıldığında kullanıcıyı uyarmak için devreye girer.
-->
**Bu ayar ayarlar listesinde görünmez; yalnızca malzeme profili tarafından değiştirilebilen dahili bir ayardır.**
