Destek Katman Kalınlığı (Support Infill Layer Thickness)
====
Desteğin güzel görünmesi gerekmediği için, sırf baskıyı hızlandırmak adına desteğin ana gövdesini modelden daha kalın katmanlarla basabilirsin. Bu ayar, destek katmanlarının kaç milimetre kalınlığında basılacağını belirler.

Önizleme ekranında destek çizgileri normalden çok daha kalınmış gibi görünür; gerçek baskıda ise nozul yatayda yayılmak yerine aşağı doğru daha kalın plastik basarak katman atlar.

![Destek katman kalınlığı normal katman yüksekliğinin üç katına ayarlanmış](../../../articles/images/support_infill_sparse_thickness.png)

* **Katların katı olmalı:** Girdiğin değer normal katman yüksekliğinin tam katı olmalıdır; değilse Cura en yakın katman yüksekliğine yuvarlar.
* **Sadece ana gövdeyi etkiler:** Bu ayar desteğin tavan veya taban arayüzünü değiştirmez, yalnızca desteğin ana gövdesine uygulanır.
* **Çift nozulda büyük hız kazancı:** Özellikle PVA gibi akışı zor veya farklı bir malzemeyle destek basıyorsan çok işe yarar. Yazıcı her katmanda nozul değiştirmek zorunda kalmadığı için ciddi zaman kazanırsın ve basılan katmanlarda daha fazla plastik aktığı için akışı geç oturan malzemeler daha sorunsuz basılır.
* **Abartma riski:** Değeri çok yükseltirsen nozul modele ve desteğe geçerken filament akış hızını sertçe artırıp azaltmak zorunda kalır. Bu geçişteki gecikme yüzünden desteğin başında eksik plastik basma, destek bitip modele geçerken de fazla plastik taşma sorunları görülebilir.
