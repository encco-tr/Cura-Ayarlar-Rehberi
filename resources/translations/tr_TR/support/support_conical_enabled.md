Konik Desteği Aç (Enable Conical Support)
====
Bu ayarı açtığınızda destek yapısının yanları dümdüz dik inmek yerine koni gibi tabana doğru daralır veya genişler. Hem destek malzemesinden tasarruf etmek hem de devrilmeye meyilli destekleri sağlamlaştırmak için kullanılır.

![Aşağı indikçe daralan destek](../../../articles/images/support_conical_enabled.png)
![Aşağı indikçe genişleyen destek](../../../articles/images/support_conical_angle_neg10.png)

Desteğin eğimi belirlediğiniz [açıya](support_conical_angle.md) göre şekillenir; aşırı incelip devrilmesini engellemek için [en düşük genişlik](support_conical_min_width.md) sınırı da koyabilirsiniz.

* **Zaman ve filament tasarrufu (Pozitif açı):** Özellikle büyük ve yüksek baskılarda destek için harcanan filamenti ve süreyi kolayca yarı yarıya azaltır.
* **Ekstra sağlamlık (Eksi açı):** Yüksekteki küçük parçaları tutan ince [kulelerin](support_use_towers.md) tabanını genişleterek baskı sırasında devrilmesini önler; karşılığında biraz daha fazla filament ve süre harcar.
* **Modelin etrafından dolanma:** [Destek Yerleşimi](support_type.md) sadece tablaya basacak şekilde ayarlıyken bile konik destek eğimli yapısı sayesinde alt parçaların etrafından dolaşıp üstteki köşe ve sarkmalara ulaşabilir.
* **Ağaç Destek ile farkı:** <!--if cura_version >= 4.7-->[Ağaç Destek (Tree Support)](support_structure.md)<!--endif--><!--if cura_version < 4.7:[Ağaç Destek (Tree Support)](../experimental/support_tree_enable.md)--> özelliğinin daha sade bir alternatifidir. Ağaç destek genelde daha fazla tasarruf sağlasa da standart destek ayarları konik destekle daha sorunsuz çalışır.
