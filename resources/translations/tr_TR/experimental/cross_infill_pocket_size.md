Cross 3D Cep Boyutu (Cross 3D Pocket Size)
====
Esnek baskılar için geliştirilen Cross 3D [iç dolgu deseni](../infill/infill_pattern.md) içinde normalde çok sert kalan 4 yönlü kesişim noktaları bulunur. Bu ayar, o kesişimlerde küçük hava cepleri bırakarak parçanın aşırı sertleşmesini engeller ve bırakılacak cebin boyutunu ayarlar.

![Varsayılan 2 mm cep boyutu](../../../articles/images/infill_pattern_cross_3d.png)
![0.5 mm cep boyutu](../../../articles/images/cross_infill_pocket_size_0_5.png)

* **Çalışma mantığı:** Desen, 4 yönlü kesişimlerin etrafındaki mesafeyi katmanlar boyunca değiştirir. Bu değer, çizgilerin birbirine tamamen temas ettiği katmanlardaki cep boyutunu belirler.
* **Üst sınır:** Oluşabilecek en büyük cep boyutu iç dolgu yoğunluğuna bağlıdır; iç dolgu çizgi mesafesinin karekök 2 katından daha büyük cep çizilmez. Bundan daha büyük bir değer girseniz de normalde etkisi olmaz; ancak [kademeli iç dolgu](../infill/gradual_infill_steps.md) veya [değişken iç dolgu yoğunluğu](cross_infill_density_image.md) kullanıyorsanız daha büyük cepler açabilmek için yüksek değer girmek işe yarayabilir.
* **Değeri artırdığınızda:** İç dolgu dikey yönde daha esnek (daha az sert) olur ve dayanımı tek noktada toplamak yerine parça geneline daha dengeli yayar.
