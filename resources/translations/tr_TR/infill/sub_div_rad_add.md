Kübik Alt Bölümlü Dolguda Dış Bölge Payı (Cubic Subdivision Shell)
====
Bu ayar, Kübik Alt Bölümlü (Cubic Subdivision) iç dolgu deseninin içe doğru seyrelmeye biraz daha içeriden başlamasını sağlar; böylece dış duvarlara yakın bölgeler daha tok ve sağlam basılır.

![Ek dış bölge payı olmadan Kübik Alt Bölümlü dolgu](../../../articles/images/sub_div_rad_add_small.png)
![5 mm ek dış bölge payı ile Kübik Alt Bölümlü dolgu](../../../articles/images/sub_div_rad_add_large.png)

Kübik Alt Bölümlü dolgu normalde dış sınıra değmeyen yan yana 8 küpün ara duvarlarını silerek iç kısmı boşaltır ve malzemeden tasarruf eder. Bu ayarı artırdığınızda o sınır içeri doğru kaydırılır ve küp duvarlarının erken silinmesi engellenir.

* **Değeri artırırsanız:** En sıkı iç dolgu parça içine doğru daha geniş bir alanda korunur. Parça daha sağlam olur ama baskı süresi ve harcanan filament artar. Değeri çok yükseltirseniz desen tamamen standart Kübik (Cubic) iç dolguya dönüşür.
* **Eksi (negatif) değer verirseniz:** Küpler arasındaki duvarlar dış sınıra daha yakın yerlerden bile kaldırılır. Kenarlara yakın kısımlardaki iç dolgu azalır, baskı hızlanır ve filament tasarrufu artar ama parça zayıflar.
