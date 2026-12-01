İç Dolgu Deseni (Infill Pattern)
====
Parçanın içini doldururken nozulun hangi geometrik deseni öreceğini seçmeni sağlar. Her desenin sağlamlık, baskı süresi, esneklik ve üst yüzey pürüzsüzlüğü açısından kendine göre artıları ve eksileri vardır.

Izgara (Grid)
----
![Izgara iç dolgu deseni](../../../articles/images/infill_pattern_grid.png)

Birbirini dik kesen iki çizgi setiyle karelerden oluşan klasik bir ızgara örer.
* Dikey yönde (katmanlara üstten bastıran yüklere karşı) en sağlam desendir.
* Çizgilerin uzandığı iki yatay yönde oldukça dayanıklıdır, ama çapraz baskılara karşı zayıf kalır.
* Üst yüzeyi çok iyi desteklediği için parçanın tepesi gayet pürüzsüz çıkar.

Çizgiler (Lines)
----
![Çizgiler iç dolgu deseni](../../../articles/images/infill_pattern_lines.png)

Her katmanda birbirine paralel düz çizgiler çeker. Varsayılan olarak her katmanda yönü 90 derece çevirdiği için ilk bakışta Izgara (Grid) gibi görünür, ancak [İç Dolgu Çizgi Yönleri (Infill Line Directions)](infill_angles.md) ayarıyla bu açı değiştirilebilir.
<!--if cura_version<4.12:* Çizgiler arası mesafe en dar olduğu için Zigzag ile birlikte en pürüzsüz üst yüzeyi veren desendir.-->
* Katmanlar birbirine sadece küçük kesişim noktalarından tutunduğu için dikey yönde zayıf kalır.
* Çizgilerin uzandığı tek yön hariç yatayda aşırı zayıftır; o yönde bile kaydırma (makaslama) kuvvetine dayanamayıp yük altında çabuk kırılır.

Üçgenler (Triangles)
----
![Üçgenler iç dolgu deseni](../../../articles/images/infill_pattern_triangles.png)

Üç farklı yönden gelen çizgilerle iç içe üçgenler örer.
* Yanlardan gelen bükme ve makaslama kuvvetlerine karşı çok dirençlidir.
* Yataydaki her yönde neredeyse eşit sağlamlık sunar.
* Üst yüzey çizgilerinin boşluktan atlama (köprüleme) mesafesi biraz uzundur; düzgün bir tepe için daha fazla üst yüzey katmanı gerekir.
* Yüksek dolgu oranlarında çizgiler aynı noktada kesişirken filament akışı kesintiye uğradığı için, yüksek yüzdelerde beklenen ekstra sağlamlığı tam veremez.

Üçgen Altıgen (Tri-hexagon)
----
![Üçgen altıgen iç dolgu deseni](../../../articles/images/infill_pattern_trihexagon.png)

Üçgenler deseni gibi üç yönde çizgi çeker ama çizgileri kaydırarak hepsinin aynı noktada üst üste binmesini engeller.
* Yatay yönde en sağlam iç dolgu desenidir.
* Her yatay yönde neredeyse eşit dayanıklılık sağlar ve makaslama kuvvetine çok dirençlidir.
* Üst yüzeyin üzerinden atlaması gereken boşluklar çok geniştir; temiz bir üst yüzey için daha fazla üst yüzey katmanı basman gerekir.

Küp (Cubic)
----
![Küp iç dolgu deseni](../../../articles/images/infill_pattern_cubic.png)

Köşesi üzerine oturtulmuş 3 boyutlu küpler örer; bu eğimli duruş sayesinde içeride havada kalan eğim (sarkma) olmadan basılabilir.
* Dikey yön dahil her yönde neredeyse eşit ve tatmin edici bir sağlamlık verir.
* Uzun dikey sıcak hava cepleri oluşturmadığı için üst yüzeyde kabarma veya çökme izi riskini azaltır.

Bölünmüş Küp (Cubic Subdivision)
----
![Bölünmüş küp iç dolgu deseni](../../../articles/images/infill_pattern_cubic_subdivision.png)

Küp deseninin akıllı halidir: tüm hacmi kaplayan büyük küpleri dış duvarlara çarptıkça 8 alt küpe bölerek örer. Böylece yükün az olduğu iç kısımlarda büyük küpler bırakıp dolgu çizgilerini en az işe yaradıkları yerlerde seyrelterek malzemeden tasarruf eder.

İçeride büyük boşluklar bıraktığı için toplam dolgu yoğunluğu seçtiğin değerin altında kalabilir. Bu deseni seçtiğinde dolgu yüzdesini ciddi oranda yüksek tutman gerekir; verimini en iyi yüksek dolgu oranlarında gösterir.
* Ağırlık ve baskı süresi oranına göre en sağlam desendir; dikey dahil her yönde eşit sayılabilecek dayanıklılık sunar.
* Dolguyu özellikle ince parçalarda ve duvar yakınlarında yoğunlaştırır; yüksek dolgu seçsen bile iç dolgunun dış duvarlardan iz yapmasını azaltıp aynı sürede daha temiz yüzey verir.
* Uzun dikey sıcak hava cepleri yapmadığı için üst yüzeyde kabarma / çökme izini azaltır.
* Geri çekme (retraction) hareketini artırdığı için esnek veya çok akışkan filamentlerde pek iyi çalışmaz; dilimleme süresi de biraz uzundur.

Oktahedron (Octet)
----
![Oktahedron iç dolgu deseni](../../../articles/images/infill_pattern_octet.png)

Dört yüzlü piramitler ve küplerden oluşan 3 boyutlu bir yapı örer; belli aralıklarla birden fazla dolgu çizgisini yan yana getirir.
* Yan yana gelen paralel çizgiler sayesinde içeride güçlü bir iskelet kurar ve parçaya binen yükü hızla bu iskelete dağıtır.
* Yaklaşık 1 cm et kalınlığına sahip orta kalınlıktaki parçalarda çok sağlamdır.
* Uzun dikey sıcak hava cepleri olmadığı için üst yüzeyde kabarma / çökme izi riskini düşürür.
* Üst yüzey için köprüleme mesafesi çok uzun kalabildiğinden üst yüzey kalitesini düşürebilir.

Çeyrek Küp (Quarter Cubic)
----
![Çeyrek küp iç dolgu deseni](../../../articles/images/infill_pattern_quarter_cubic.png)

Piramit ve kesik piramitlerden oluşan 3 boyutlu bir desen örer; yer yer paralel çizgileri yan yana dizerek destek oluşturur.
* Octet desenine benzer ama iki farklı yöne bakan iki ayrı iç iskelet kurar; tek tek biraz daha zayıf olsalar da yükü bu iskeletlere çok daha kısa mesafeden aktarır.
* Birkaç milimetre kalınlığındaki ince parçalarda oldukça sağlam sonuç verir.
* Uzun dikey sıcak hava cepleri yapmadığı için üst yüzeyde kabarma / çökme izini azaltır, ancak uzun köprüleme mesafesi yüzünden üst yüzey kalitesini düşürebilir.

Eş Merkezli (Concentric)
----
![Eş merkezli iç dolgu deseni](../../../articles/images/infill_pattern_concentric.png)

Dış duvarlara paralel olarak iç içe halkalar çizer.
* %100 dolgu kullanırken en sağlam sonucu veren desendir; çizgiler birbirini kesmez ve yükü duvar yönünde dengeli dağıtır.
* Düşük dolgu oranlarında tüm yatay yönlerde çok zayıf ve yumuşaktır, en esnek baskıları verir (dikeyde yataydan daha sağlamdır).
* %100 dolguda halkaların merkezde birleştiği yuvarlak şekillerde plastik ortada topaklanabilir ve baskı güvenilirliği düşebilir.
* Bazı parça şekillerinde iç halkalar boşlukta asılı kalabilir; hem zaman hem filament harcayıp hiçbir sağlamlık katmaz. %100 dışında yatayda en zayıf desendir.

Zigzag (Zigzag)
----
![Zigzag iç dolgu deseni](../../../articles/images/infill_pattern_zigzag.png)

Çizgiler (Lines) desenine benzer ama nozul satır sonlarında akışı kesmeden tek bir kesintisiz zig-zag çizgisi halinde gider.
* %100 dolgu kullanırken ikinci en sağlam desendir ve yuvarlak şekillerde Eş Merkezli (Concentric) desene göre daha sorunsuz basılır.
* Çizgiler arası mesafe en dar olduğu için Çizgiler deseniyle birlikte en pürüzsüz üst yüzeyi verir.
* Katmanlar arası temas noktaları küçük olduğu için dikeyde zayıf kalır; yatayda da çizgilerin uzandığı yön dışında aşırı zayıftır ve makaslama yüküne dayanamaz.

Çapraz (Cross)
----
![Çapraz iç dolgu deseni](../../../articles/images/infill_pattern_cross.png)

İçeriyi haç/artı şeklini andıran tek parça kıvrımlı bir yolla doldurur.
* Yatayda uzun düz çizgiler olmadığı için çevrenin her yerinde eşit yumuşaklıkta, sıkılabilir bir yapı sunar; yumuşak ve esnek parçalar için çok iyidir.
* Hiç geri çekme (retraction) yaptırmadığı için esnek filamentlerle basması çok rahattır.
* Dikeyde yataydan daha sağlamdır, yatay yönlerin tamamında çok zayıftır ve dilimlemesi uzun sürer.

3B Çapraz (Cross 3D)
----
![3B Çapraz iç dolgu deseni](../../../articles/images/infill_pattern_cross_3d.png)

Çapraz (Cross) deseninin Z ekseni boyunca da dalgalanan halidir; böylece dikey sertliği de kırar.
* Yatay ve dikey dahil her yönde eşit yumuşaklık verir; yumuşak ve sıkılabilir esnek baskılar için en kullanışlı desendir.
* Düz uzun çizgiler ve geri çekme (retraction) hareketi içermediği için esnek filamentlerle kolayca basılır.
* Her yönde oldukça zayıftır ve dilimlemesi uzun sürer.

Jiroid / Dalgalı (Gyroid)
----
![Jiroid iç dolgu deseni](../../../articles/images/infill_pattern_gyroid.png)

Her katmanda yön değiştiren dalgalı, 3 boyutlu akıcı çizgiler örer.
* İçeride birbiriyle bağlantılı açık kanallar bıraktığı için sıvıyı tamamen geçirir; suda eriyen malzemeler veya sıvı/reçine doldurulacak işler için çok kullanışlıdır.
* Her yönde eşit sağlamlık verir ama çok sert değildir; esnek filamentlerde Cross (3D) desenlerine göre biraz daha tok ve az yumuşak bir his verir.
* Çizgiler üst üste binmediği için yüzey gerilimi yüksek filamentlerde bile akış çok tutarlı ve sorunsuz olur; makaslamaya karşı da dirençlidir.
* Dilimlemesi uzun sürer ve çok büyük G-code dosyaları üretir. Saniyede çok fazla hareket komutu içerdiği için bazı yazıcılar veya düşük baud hızındaki USB bağlantıları bu hıza yetişmekte zorlanabilir.

<!--if cura_version>=4.12-->
Şimşek (Lightning)
----
![Şimşek iç dolgu deseni](../../../articles/images/infill_pattern_lightning.png)
![Şimşek deseni yan duvarlardan yukarı doğru dallanarak büyür](../../../articles/images/infill_pattern_lightning_side.png)

Sadece üst yüzeyi ayakta tutmayı hedefleyen, yan duvarlardan dallanarak büyüyen minimum destek desenidir; seçtiğin dolgu yoğunluğuna sadece en üst yüzeyin hemen altında ulaşır.
* Parçanın alt ve orta kısımlarını neredeyse boş bıraktığı için ciddi anlamda zaman ve filament tasarrufu sağlar.
* Dolgu yoğunluğunu artırdığında süre ve malzeme maliyetini neredeyse hiç artırmadan tüm desenler içindeki en iyi üst yüzey kalitesini almanı sağlar.
* Çoğu yerde duvara dayanan iç dolgu olmadığı için dış yüzeyde dolgu izinin belli olmasını önler.
* Parçanın sağlamlığına anlamlı bir katkısı yoktur; sadece görsel ve dekoratif baskılar için uygundur.
<!--endif-->
