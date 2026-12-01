Destek Deseni (Support Pattern)
====
Desteğin iç yapısının hangi desenle basılacağını buradan seçebilirsin. Her desenin sağlamlık, söküm kolaylığı ve sarkma kalitesi açısından artıları ve eksileri vardır.

Çizgi (Lines)
----
![Çizgi deseni](../../../articles/images/support_pattern_lines.png)

Düz, paralel çizgiler basar. Çizgiler varsayılan olarak, tuttuğu modelin alt yüzey çizgilerine dik gelmeyecek şekilde açılı yerleştirilir.
* Tüm desenler arasında modelden sökmesi en kolay olanıdır. Tablaya çok yakın çıkıntılarda maket bıçağıyla bile rahatça temizlenir.
* Zikzak ile birlikte en iyi sarkma/alt yüzey kalitesini verir.
* Çizgiler birbirine bağlı olmadığı için yüksek baskılarda devrilmeye en müsait desendir.

Izgara (Grid)
----
![Izgara deseni](../../../articles/images/support_pattern_grid.png)

Birbirini dik kesen iki sıra çizgi basarak karelerden oluşan bir ağ kurar. Varsayılan olarak etrafına bir dış duvar döner.
* Çok sağlamdır, devrilmez ve baskı güvenliğini artırır.
* Çizgiler arası nispeten açık olduğu için alt yüzey kalitesi orta seviyededir.
* Esnemediği için parçadan sökmesi zor olabilir.

Üçgen (Triangles)
----
![Üçgen deseni](../../../articles/images/support_pattern_triangles.png)

Birbirini 60 derece açıyla kesen üç sıra çizgiyle eşkenar üçgenler oluşturur. Varsayılan olarak etrafında bir dış duvar bulunur.
* En taş gibi, en sağlam destek desenidir.
* Çizgiler birbirinden çok uzak kaldığı için alt yüzey kalitesi zayıftır.
* Hiçbir yöne esnemediği için sökmesi oldukça zordur.

Eşmerkezli (Concentric)
----
![Eşmerkezli deseni](../../../articles/images/support_pattern_concentric.png)

Dıştan içe doğru birbirine eşit aralıklı iç içe halkalar halinde basılır.
* Çizgiler sık olduğu için modele dik denk geldiğinde pürüzsüz bir alt yüzey verir.
* Halkalar geniş bir tabana oturduğu için oldukça sağlamdır.
* İçe doğru kolayca büküldüğü için sökmesi rahattır.
* Genelde tutacağı dış duvarlara paralel denk gelir; bu yüzden bazı duvarlar hiç desteklenmeyip sarkabilir.
* Bazen desteğin bir kısmının havada asılı kalmasına yol açabilir.

Zikzak (Zigzag)
----
![Zikzak deseni](../../../articles/images/support_pattern_zigzag.png)

Çizgi (Lines) desenine benzer ama çizgilerin uçları birbirine bağlıdır.
* Tek parça halinde durduğu için oldukça sağlamdır, kolay kolay devrilmez.
* Çizgi deseniyle birlikte en iyi alt yüzey kalitesini sunar.
* İçe doğru esner ve ucundan çektiğinde şerit halinde tek seferde sökülür.
* Neredeyse her katmanı tek bir sürekli çizgiyle bastığı için geri çekme (retraction) ve boş gezme hareketlerini en aza indirir.

Çapraz (Cross)
----
![Çapraz deseni](../../../articles/images/support_pattern_cross.png)

Destek alanının içini artı/çapraz şekillerden oluşan kıvrımlı bir desenle doldurur.
* Uzun düz çizgiler olmadığı için en kolay bükülen ve esneyen desendir.
* Neredeyse tamamen tek çizgiyle basıldığı için geri çekme ve boş hareket sayısını minimumda tutar.

<!--if cura_version >= 4.1-->
Jiroit (Gyroid)
----
![Jiroit deseni](../../../articles/images/support_pattern_gyroid.png)

Katmanlar boyunca yönü değişen dalgalı bir yapıdadır.
* Oldukça sağlam bir desendir, baskı güvenliğini artırır.
* Destek içindeki hava boşlukları birbiriyle bağlantılı tek bir hacim oluşturur. Suda veya çözücüde eriyen destek filamenti kullanıyorsan, altta tutunma kenarlığı (Brim) olsa bile sıvının desteğin en iç noktalarına kadar ulaşıp desteği daha hızlı eritmesini sağlar.
* Havada kalan çıkıntıdaki tüm çizgileri yönünden bağımsız olarak eşit şekilde destekler.
<!--endif-->
