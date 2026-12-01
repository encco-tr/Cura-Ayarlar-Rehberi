Duvar Basım Sırasını İyileştir (Optimize Wall Printing Order)
====
Bu ayar açıldığında Cura, dilimleme sırasında biraz daha fazla zaman harcayarak duvarların basım sırasını yeniden düzenler. Amaç, aynı bölgedeki tüm duvarları peş peşe basıp nozulun boşta gezmesini ve geri çekme (ipliklenmeyi önleme) sayısını azaltmaktır.

![İyileştirme kapalıyken nozul daha çok boşta gezer](../../../articles/images/optimize_wall_printing_order_disabled.gif)
![İyileştirme açıkken aynı parçanın duvarları peş peşe basılır](../../../articles/images/optimize_wall_printing_order_enabled.gif)

Ayar **açıldığında** nozul tüm parçaların önce iç duvarlarını bitirip sonra dış duvarlarına geçmek yerine, tek bir kısmın tüm duvarlarını bitirip öyle diğer kısma geçer. Bu genelde olumlu bir şeydir ama şu durumlara dikkat etmek gerekir:
* **Ölçü hassasiyeti:** Bir duvar henüz soğuyup sertleşmeden hemen yanına yeni duvar basıldığı için bazı parçalarda ölçülerde ufak sapmalar olabilir.
* **Akış farkı ve yüzey izleri:** İç duvar ile dış duvar genişlikleri (yani filament akış hızları) birbirinden çok farklıysa, bu sıralama akış hızının çok sık değişmesine neden olur. Bunun sonucunda daha belirgin bir [katman birleşim izi (dikiş izi)](../troubleshooting/seam.md) ya da yüzeyde [topaklanma / pütürler](../troubleshooting/blobs.md) çıkabilir. Çizgi genişliği baskı kalitesini bu gezme tasarrufundan daha çok etkilediği için, böyle bir sorun gördüğünde bu ayarı kapatmak daha doğrudur.
