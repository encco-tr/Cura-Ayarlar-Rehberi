Tabladan Kalkma / Çarpılma (Warping)
====
Warping, baskı sırasında veya sonrasında parçanın özellikle alt köşelerinin tabladan yukarı doğru kıvrılması ya da ince kısımların dalgalanıp şeklinin bozulması sorunudur.

![Parçanın uç kısımları yukarı doğru kıvrılmış](../../../articles/images/warping.jpg)

Neden Olur?
----
Bunun arkasında birkaç etken vardır ama temel sebep, erimiş plastiğin içindeki gerilimdir. Plastik tam yumuşak kıvamdayken (camsı geçiş sıcaklığında) lastik veya sakız gibi davranır; nozul uzun bir çizgi çekerken plastiği çekiştirip uzatır, uzaklaştığında ise plastik eski haline dönmek için büzülür. Özellikle üst ve alt yüzeylerdeki gibi çok sayıda paralel çizgi aynı anda büzülünce parçayı kendine doğru çekip kıvırır.

İkinci sebep ise soğumaya bağlı çekmedir (büzülme). Çoğu malzeme soğudukça küçülür; parça her yerinden eşit soğumazsa bir bölge diğerinden fazla çekerek parçayı yamultur ve soğuma tamamlandığında bu bozukluk kalıcı hale gelir.

Bazı filamentler yapıları gereği diğerlerinden daha fazla büzülür. Yaygın 3D baskı malzemelerinin camsı geçiş sıcaklığından oda sıcaklığına inerken ortalama büzülme oranları şöyledir (marka ve karışıma göre değişebilir, oran arttıkça kalkma riski büyür):
* PLA: %0,21
* ABS: %0,70
* TPU: %0,63
* HIPS: %0,64
* PETG ve CPE: %0,45
* Naylon (Nylon): %0,62
* PC: %0,70
* PP: %1,2

Ayrıca doluluk farkları da çarpılmayı tetikler. Tam dolu basılan üst ve alt yüzeyler ile içi boşluklu olan iç dolgu aynı oranda büzülmez; bir taraf diğerini çekiştirir. En çok da baskının en alt kısmında görülür: çünkü alt yüzey ısıtmalı tabladan dolayı sıcak kalırken üst kısımlar daha hızlı soğur ve büyük bir sıcaklık farkı oluşur. Üstelik [alt yüzey deseni](../top_bottom/top_bottom_pattern.md) Çizgiler (Lines) veya Zikzak (Zigzag) seçiliyse uzun, düz ve paralel çizgiler hep birlikte aynı yöne çekerek köşeleri tabladan söker.

Nasıl Önlenir?
----
* Kalkma tabana yakın kısımda oluyorsa [ilk katman alt yüzey desenini](../top_bottom/top_bottom_pattern_0.md) Eş Merkezli (Concentric) yapın. Böylece çizgiler tek yönde güç birliği yapmaz, iç gerilim merkeze doğru eşit dağılır. Yetmezse genel [üst ve alt yüzey desenini](../top_bottom/top_bottom_pattern.md) de Eş Merkezli (Concentric) seçebilirsiniz.
<!--if cura_version>=5.0-->* Parça içindeki gerilimi azaltmak için [duvar basma yönünü katmanlarda değiştirme (Alternate Wall Directions)](../experimental/material_alternate_walls.md) ayarını açın.<!--endif-->
* Parça içindeki sıcaklık farkını azaltmak için [tabla sıcaklığını](../material/material_bed_temperature.md) biraz düşürmeyi deneyin; böylece parça daha dengeli soğur.
* Yazıcınız kapalı kabinli ve ısıtmalıysa ortamı sıcak tutmak kalkmayı ciddi oranda azaltır; çünkü tabla, nozul ve ortam arasındaki sıcaklık farkı azalır ve plastik [tavlanarak](https://en.wikipedia.org/wiki/Annealing_%28glass%29) iç gerilimini atar. Yazıcınız destekliyorsa [baskı haznesi sıcaklığını](../material/build_volume_temperature.md) artırabilirsiniz.
* Tablaya tutunmayı güçlendirmek için [tutunma kenarlığı (Brim) genişliğini](../platform_adhesion/brim_width.md) veya [alt taban (Raft) payını](../platform_adhesion/raft_margin.md) artırın.
* [Tutunma kenarlığı (Brim) yerine alt taban (Raft)](../platform_adhesion/adhesion_type.md) kullanmak, parçayı doğrudan tabladan ayırıp araya çarpılmaya dirençli sağlam bir taban koyar.
* [Hava akımı kalkanı (Draft Shield)](../experimental/draft_shield_enabled.md) ile baskı almayı deneyin. Parçanın etrafına örülen bu duvar, dışarıdaki hava akımının baskıyı erken soğutmasını engeller. Ancak bu kalkanın kendisi de büzülüp koparsa baskıda yoğun ipliklenme veya spagetti karmaşası oluşabileceğini unutmayın.
* PLA gibi daha az büzülen bir filament tercih edin.
* Model üzerinde değişiklik yapma şansınız varsa, tablaya basan çok keskin dış köşeleri hafifçe yuvarlatın. Böylece büzülme kuvveti tek bir sivri noktada toplanmaz ve köşenin kalkma ihtimali azalır.
