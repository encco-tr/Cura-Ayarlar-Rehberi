Duvar Geçiş Açısı Eşiği (Wall Transitioning Threshold Angle)
====
Bu ayar, birbirine neredeyse paralel veya dar açıyla yaklaşan duvarların arasını doldururken Cura'nın hangi açıdan itibaren değişken genişlikli çizgiler kullanmaya başlayacağını belirler. Belirlediğiniz açıdan daha sivri köşeler değişken genişlikli çizgilerle, daha geniş açılı yerler ise sabit genişlikli duvarlarla doldurulur.

![10° üzerindeki açılarda artık geçiş oluşturmuyor](../../../articles/images/wall_transition_angle.png)

Bu ayarı değiştirirken iki tarafı dengelemek gerekir:
* **Değişken genişlik devreye girdiğinde (açıyı artırırsanız):** Dar köşelerde boşluk kalmaz, aynı yerin üzerinden iki kez geçilmez ve parça ölçüleri daha doğru çıkar. Ancak ince yerlerde yüzeyde dalgalanma gibi görünen ek köşeler oluşabilir, boş hareketler artar ve yazıcı akışı çok hızlı değiştirirken zorlanabilir.
* **Sabit genişlik tercih edildiğinde (açıyı azaltırsanız):** Yüzeyler genellikle daha pürüzsüz görünür ama çok sivri köşelerde ufak boşluklar kalabilir.

Katman önizlemesine bakarak sivri köşelerdeki boşlukları giderecek kadar açıyı açıp, yüzeyi bozmamak için mümkün olduğunca düşük tutmak en iyi yöntemdir. Açıyı 0° yapsanız bile birbirine tam paralel iki duvar arasındaki boşluğu doldurmak için çizgi genişliği her zaman otomatik ayarlanır.

**Bu ayar yalnızca dış duvarlar için değil; ek üst/alt yüzey duvarları, destek duvarları, iç dolgu duvarları ve eş merkezli (concentric) desenler için de geçerlidir.**
