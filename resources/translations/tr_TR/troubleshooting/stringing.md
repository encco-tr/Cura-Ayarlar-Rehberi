İpliklenme / Örümcek Ağı Sorunu (Stringing)
====
Yazıcı bir katmanda bir parçayı bitirip boşluktan geçerek başka bir noktaya giderken filament basmayı geçici olarak durdurmalıdır. Nozul havada gezerken ucundan incecik plastik sızmaya devam ederse iki nokta arasında örümcek ağı gibi iplikler oluşur.

![Nozulun bir parçadan diğerine geçerken bıraktığı ince plastik iplikler](../../../articles/images/stringing.jpg)

Nozul her katmanda aynı noktadan geçiş yaptığı için bu iplikler çoğu zaman üst üste binip dikey bir ağ ya da pütürlü topaklar oluşturur. Ayrıca yolda boşa akan plastiği dilimleyici hesaplayamadığı için, nozul yeni parçaya geçtiğinde ilk kısımlarda eksik plastik basma (boşluklu baskı) sorunu da yaşanabilir. İpliklenme iç dolgu içinde kalıyorsa genelde sorun yaratmaz; ancak çok yoğunsa orada da eksik akışa yol açabilir.

Neden olur?
----
Nozul baskı yaparken içeride yay gibi sıkışmış bir basınç birikir. Makine filament itmeyi durdurup boşluktan geçerken bu basınç hemen sıfırlanmaz ve erimiş plastiği dışarı doğru iter.

Geri çekme (retraction) yapılsa bile nozulun ucundaki plastik sıvı halde olduğu için katı bir çubuk gibi tamamen geri gelmez. Nozul ucunda kalan erimiş damla, plastik fazla akışkansa hareket sırasında aşağı sızarak iplik bırakır.

Nasıl önlenir?
----
İpliklenmeyi kesmenin en temel yolu geri çekme (ipliklenmeyi önleme) ayarlarını doğru yapmaktır:

* **[Geri çekme (Retraction)](../travel/retraction_enable.md) ayarının açık olduğundan emin olun:** Baskı süresini biraz uzatsa da ipliklenmeyi büyük ölçüde ortadan kaldırır.
* **[Baskı sıcaklığını](../material/material_print_temperature.md) düşürün:** Plastik daha az akışkan hale gelir ve boşta akması azalır; ayrıca geri çekme çok daha verimli çalışır.
* **[Geri çekme hızını](../travel/retraction_speed.md) artırın:** Özellikle kıvamlı filamentlerde kısa geçişlerde nozul içinde hızlı bir vakum etkisi yaratarak plastiği içeride tutar.
* **[Geri çekme mesafesini](../travel/retraction_amount.md) artırın:** Uzun mesafeli boş geçişlerde filamenti nozulun daha serin bölgesine çekerek eriyip damlamasını yavaşlatır.
* **Geri çekme sınırlarını gevşetin:** Cura filamenti dişliyle aşındırmamak için belirli bir uzunlukta yapılabilecek geri çekme sayısını sınırlar; sınır dolunca ipliklenmeyi göze alıp geri çekme yapmaz. Besleyici dişliniz filamenti ezmiyorsa [izin verilen maksimum geri çekme sayısını](../travel/retraction_count_max.md) artırın veya [sayım yapılan filament mesafesini](../travel/retraction_extrusion_window.md) kısaltın.
* **[Parça içinden gezme (Combing)](../travel/retraction_combing.md) ayarını daha fazla bölgede açın:** İpliklenmeyi tamamen yok etmez ama nozulun dışarıdan atlamak yerine modelin içinden geçmesini sağlayarak izleri içeride gizler.
* **[Duvar basım sırasını optimize etmeyi](../shell/optimize_wall_printing_order.md) kullanın:** Parçalar arası gereksiz gidiş-gelişleri azaltır, böylece iplik oluşacak geçiş sayısı düşer.
* **[Boşta hareket hızını](../speed/speed_travel.md) artırın:** Uzun geçişlerde nozul çok hızlı atlayacağı için oluşan iplikler incelir (kısa mesafelerde ivmelenme sınırından dolayı pek fark yaratmaz).
* **Daha dar nozul kullanın:** Küçük çaplı bir nozuldan erimiş plastiğin kendiliğinden sızması daha zordur.
