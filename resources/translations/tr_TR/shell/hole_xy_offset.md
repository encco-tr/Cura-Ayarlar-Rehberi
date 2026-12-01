Delikler İçin Yatay Genişleme (Hole Horizontal Expansion)
====
3D baskılarda dikey delikler genelde çizimdeki ölçüden biraz daha dar çıkar; bu ayar sadece delikleri yatayda genişleterek vida ve millerın tam oturmasını sağlar.

![Vida ve mil geçecek delikler dar çıktığı için parçalar oturmuyor](../../../articles/images/hole_xy_offset_0.png)
![Parçanın dış ölçüsü değişmeden sadece delikler genişletilmiş](../../../articles/images/hole_xy_offset.png)

Sıcak plastik yoğun yapısı nedeniyle dairesel bir köşe dönerken nozulun peşinden içe doğru hafifçe sürüklenir. Bu yüzden yuvarlak delikler biraz daralır. Normal [Yatay Genişleme](xy_offset.md) tüm parçayı büyütüp küçültürken, bu ayar sadece etrafı tamamen kapalı delikleri değiştirir.

Ayarlarken dikkat etmen gerekenler:
* **Yarıçapa etki eder:** Delik her yönden eşit genişlediği için girdiğin değer **çapa değil yarıçapa** uygulanır (örneğin `+0.1 mm` yazarsan delik çapı toplam `0.2 mm` büyür).
* **Artı (+) / Eksi (-) değer:** Pozitif değer delikleri büyütür, negatif değer ise küçültür.
* **Normal yatay genişleme ile birleşimi:** İkisi aynı anda açıksa önce delikler genişletilir, sonra genel yatay genişleme uygulanır. İnce duvarlı parçalarda delik önce fazla büyürse o ince duvar tamamen yok olabilir.
* **Sadece yatay düzlemdeki kapalı delikler:** Yalnızca parçanın üstünden altına bakan dikey delikleri ayarlar; yan duvarlardaki deliklere dokunmaz. Ayrıca bir tarafta en ufak bir açıklık varsa Cura orayı kapalı delik saymaz.
* **Kutu ve kap içi uyarısı:** Bir katmanda etrafı tamamen duvarla çevrili her boşluk (örneğin bir kutunun içi) delik sayılır. Kutunun yan duvarında bir pencere veya açıklık varsa, o açıklığa denk gelen katmanlarda genişleme uygulanmaz; bu da kutunun iç duvarında tam o hizada belirgin bir basamak izi çıkarabilir.
