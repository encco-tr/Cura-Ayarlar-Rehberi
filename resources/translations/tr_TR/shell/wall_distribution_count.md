Duvar Genişliği Dağıtım Sayısı (Wall Distribution Count)
====
Cura, modelin şekline tam oturması için duvar çizgilerinin genişliğini değiştirebilir. Bu ayar, mevcut boşluğu doldurmak için merkezden dışa doğru kaç duvar sırasının genişliğinin esnetileceğini belirler.

![Değişiklik sadece merkezde toplandığında çizgi genişlikleri çok değişken olur](../../../articles/images/wall_distribution_count_1.png)
![Değişiklik birçok duvara yayıldığında genişlik farkları yumuşar](../../../articles/images/wall_distribution_count_5.png)

Genişliği sürekli değişen duvarları basmak, sabit genişlikli duvarlara göre daha zordur; çünkü filament akışının değişmesi zaman alır ve keskin dönüşlerde yüzeyde titreşim izi (ringing) çıkabilir. Bu yüzden Cura, genişlik değişimlerini dış yüzeyden olabildiğince uzakta, en içteki duvarlarda tutmaya çalışır. Dış duvar sırası yüzey kalitesi için mümkün olduğunca sabit kalınlıkta bırakılır; ancak parça sadece dış duvarlardan oluşacak kadar inceyse dış duvarlar da daraltılır.

Bu sayı merkezden iki yana doğru sayılır; yani değeri `2` yaparsanız merkezde en fazla 4 duvar sırasının genişliği ayarlanır (yine de en içtekiler daha fazla esnetilir).

Bu ayarı **artırdığınızda / azalttığınızda**:
* **Düşük tutmak (önerilen):** Tüm genişlik oynaklıklarını parçanın tam ortasına gizler, dış yüzey daha temiz çıkar. Çoğu baskıda en düşük değerde bırakmak en iyi sonucu verir.
* **Artırmak:** Genişlik değişimini daha fazla duvara paylaştırır, böylece ani akış sıçramaları azalır. TPU gibi esnek veya akış kontrolü zor filamentlerde faydalı olabilir; ancak akış değişimini tamamen ortadan kaldırmaz.

**Bu ayar yalnızca normal duvarları değil; ekstra üst ve alt yüzey duvarlarını, destek duvarlarını, iç dolgu duvarlarını ve eş merkezli desenleri de etkiler.**
