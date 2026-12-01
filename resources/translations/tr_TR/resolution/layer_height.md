Katman Yüksekliği (Layer Height)
====
Yazıcının üst üste koyduğu her bir plastik katmanın milimetre cinsinden kalınlığıdır. Baskının dış görünümünü ve toplam süresini en çok etkileyen temel ayardır.

![0.1 mm katman yüksekliği](../../../articles/images/layer_height_0.1.png)
![0.3 mm katman yüksekliği](../../../articles/images/layer_height_0.3.png)

* **Katmanı inceltirseniz (ör. 0.12 mm):** Katman izleri ve eğimli yüzeylerdeki merdiven görüntüsü azalır, çok daha pürüzsüz ve detaylı bir baskı alırsınız. Alt ve üst yüzeylerdeki ince detaylar daha net çıkar. Ancak baskı süresi ciddi şekilde uzar.
* **Katmanı kalınlaştırırsanız (ör. 0.28 mm):** Nozul daha az tur atacağı için baskı süresi çok kısalır. Ayrıca katman birleşim sayısı azaldığı için parça belirli bir noktaya kadar daha sağlam ve esnemeye karşı dirençli olur, fakat katman çizgileri belirginleşir.

Katman yüksekliği ve hazır profiller
----
Katman yüksekliği değiştikçe nozuldan akan plastik miktarı da değişir; bu durum baskı sıcaklığını, soğutmayı ve köşe keskinliğini doğrudan etkiler. Örneğin katmanı kalınlaştırdığınızda ısı kaybını dengelemek için sıcaklığı biraz artırmanız gerekebilir. Bu yüzden sıfırdan değer girmek yerine, istediğiniz kalınlığa yakın hazır bir kalite profilinden (Recommended kaydırıcısı veya Custom profil listesi) başlamak her zaman daha iyi sonuç verir.

Ek notlar
----
Çok ince katmanlarda yazıcınızın Z ekseni adım hassasiyetine dikkat edin; katman yüksekliğini Z adımının tam katı seçmezseniz bazı katmanlar diğerlerinden kalın çıkıp yatay dalgalanma (banding) yapabilir.

**Bu ayar ilk katmanı ve alt taban (Raft) katmanlarını etkilemez; onların kalınlığı ayrı ayarlardan verilir. Uyarlanabilir katmanlar (Adaptive Layers) açıkken ise buradaki değer sadece başlangıç referansı olarak alınır.**
