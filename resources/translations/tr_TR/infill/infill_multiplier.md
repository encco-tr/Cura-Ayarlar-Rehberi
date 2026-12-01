İç Dolgu Çizgi Çarpanı (Infill Line Multiplier)
====
Bu ayarı artırdığınızda Cura, tek bir iç dolgu çizgisi basmak yerine hemen yanına bitişik ekstra dolgu çizgileri ekler.

![Çarpan 3 olarak ayarlandığında](../../../articles/images/infill_multiplier.png)

Bu yöntem dolguyu [İç Dolgu Yoğunluğu](infill_sparse_density.md) ayarının ötesinde sıkılaştırır; ancak çizgileri eşit aralıklarla yaymak yerine birbirine yaslı gruplar halinde basar. Çizgiler yan yana binip birbirine destek olduğu için sadece yoğunluk yüzdesini artırmaya kıyasla daha tok bir iç yapı elde edebilirsiniz.

Çarpan olarak tek bir sayı girdiğinizde asıl dolgu çizgileri yerinde kalır, ekstra çizgiler desen boşluklarının etrafında dönerek eklenir. Çift sayı girdiğinizde ise orijinal çizgiler kaldırılır ve yerlerine doğrudan bu ikili/dörtlü döngü çizgileri konur.

Yoğunluğu aynı oranda artırmakla karşılaştırıldığında baskıda şu farklar görülür:
* Yan yana yaslanan çizgiler yanlamasına gelen zorlamalara karşı birbirini tuttuğu için iç dolgu daha sert olur (dolgu çizgi genişliğini artırmaya benzer bir etki verir).
* Kalınlaşan dolgu demetleri üst ve alt yüzeyin altında daha belirgin iz bırakabilir, yüzey pürüzsüzlüğü biraz düşebilir.
* Çizgiler tek bir noktada toplandığı için aradaki açık boşluklar büyür; bu da üst ve alt yüzeyin aralarda sarkmasına ve üst yüzeyde kabarma / çökme izine (pillowing) zemin hazırlar.

**İç dolgu yoğunluğu %100 veya daha yüksekse bu ayarın hiçbir etkisi olmaz.**
