En Fazla Geri Çekme Sayısı (Maximum Retraction Count)
====
Bu ayar, kısa bir filament parçası üzerinde üst üste yapılabilecek geri çekme (retraction) sayısını sınırlar. Besleme dişlisi aynı noktadaki filamenti sürekli ileri geri çekiştirirse filamenti ezer ve artık tutamaz hale gelir; bu sınır, filamentin dişlide yenmesini ve akışın kesilmesini önler.

Bu sınır, [En Az Akış Mesafesi Penceresi](retraction_extrusion_window.md) ayarında belirtilen kayan bir filament uzunluğu boyunca geçerlidir. O mesafe içinde izin verilen sayı dolduğunda, sıradaki geçişlerde geri çekme yapılmaz ve nozul doğrudan geçer.

![Belirli bir filament uzunluğu boyunca yapılan geri çekmelerin görselleştirilmesi](../../../articles/images/retraction_count_max.svg)

Örneğin pencere uzunluğu 3 mm ve en fazla geri çekme sayısı 10 ise, 10. geri çekmeden bu yana filament üzerinde en az 3 mm ilerlenmeden yeni bir geri çekme yapılmaz.

* **Sayıyı azaltınca**: Besleme dişlisi filamenti daha az hırpalar; özellikle PVA veya yumuşak filamentlerde ezilme ve tıkanma riskini düşürür. Ancak sınır çabuk dolacağı için bazı geçişlerde geri çekme atlanır ve ipliklenme artar.
* **Sayıyı artırınca**: Daha çok noktada geri çekme yapılabildiği için ipliklenme azalır; fakat ince detaylı ve sık geri çekmeli yerlerde filament dişlide aşınabilir.
