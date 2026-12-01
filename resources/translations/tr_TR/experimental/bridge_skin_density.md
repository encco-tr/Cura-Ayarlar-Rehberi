Köprü Alt Yüzey Yoğunluğu (Bridge Skin Density)
====
Boşluktan atlayan (köprüleme yapan) ilk katmandaki alt yüzey çizgilerinin birbirine ne kadar sıkı veya aralıklı basılacağını ayarlar. %100 yaparsan çizgiler yan yana sıfır oturur, düşürürsen aralarında boşluk kalır.

![%100 yoğunlukta çizgiler birbirine sıfır yapışarak basılır](../../../articles/images/bridge_skin_density_100.png)
![%50 yoğunlukta çizgilerin arasında boşluk bırakılır](../../../articles/images/bridge_skin_density_50.png)

Bu ayarda iki durum birbiriyle yarışır: çizgilerin birbirine tutunması ve soğuma.

* **Artırırsan (%100'e yaklaştırırsan):** Çizgiler yan yana dizilip birbirine yapışır. Yeni basılan çizgi bir öncekine hafifçe yaslandığı için köprünün altı tel tel ayrılmaz, daha bütün ve düzgün görünür. Ancak hava aralığı kalmadığı için filament daha geç soğur.
* **Azaltırsan:** Çizgilerin arasında boşluk kaldığı için fan havası her çizginin etrafından dolaşır ve plastik çok daha çabuk donar. Bu da sarkmayı azaltır; tabii soğutma fanın açıksa işe yarar (yüksek sıcaklık isteyen ve fansız basılan filamentlerde soğuma avantajı işlemez).
* **Hangisi daha iyi?** Filamentin akışkanlığına, donma hızına ve fan gücüne göre değişir; yazıcında ufak denemelerle ideal değeri bulman gerekir.

**[Köprü Alt Yüzey Akışı (Bridge Skin Flow)](bridge_skin_material_flow.md) %100'ün altındaysa çizgiler inceleceği için, yoğunluğu %100 yapsan bile çizgiler arasında yine hafif boşluklar kalacaktır.**
