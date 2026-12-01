Yüzeydeki Topak ve Sivilce İzleri (Blobs)
====
Baskının yan duvarlarında beliren küçük nokta, sivilce veya çizgi şeklindeki çıkıntılara topaklanma (blob) denir. Hem parçanın görüntüsünü bozar hem de birbiri içinde kayarak çalışan mekanik parçalarda sürtünmeyi artırır.

![Model yüzeyinde oluşan küçük topak ve sivilce izleri](../../../articles/images/blobs.jpg)

3D baskıda en sık karşılaşılan bu sorunun birden fazla sebebi olabilir. Aşağıda başlıca nedenleri ve çözüm yollarını bulabilirsiniz.

Nozulun aniden yavaşlaması
----
Nozul bir çizgide öncekilere göre daha yavaş ilerlerse o noktaya daha fazla plastik yığar. Fazla gelen plastik dış duvardan taşarak topak oluşturur.

Yazıcı besleme hızını da düşürse bile, nozul ucundaki basıncın ve plastik akışının azalması birkaç saniye sürer. Bu kısa sürede dışarı fazla erimiş filament çıkar ve yüzeyde pütür bırakır.

Bunu önlemek için şu ayarlara bakın:
* Ani yavaşlama olmaması için [dış duvar hızını](../speed/speed_wall_0.md), hemen öncesinde basılan [iç duvarlar](../speed/speed_wall_x.md) veya [iç dolgu](../speed/speed_infill.md) hızıyla eşitleyin.
* Nozulun köşelerde gereğinden fazla yavaşlamaması için [dış duvar köşe dönüş sertliğini (Jerk)](../speed/jerk_wall_0.md) artırın.
* Yazıcı anakartının G-code komutlarına yetişemeyip nozulu yavaşlatmaması için çözünürlüğü düşürün ([Maksimum Çözünürlük](../meshfix/meshfix_maximum_resolution.md) değerini artırın ve [Maksimum Sapma](../meshfix/meshfix_maximum_deviation.md) ayarını yükseltin).
<!--if cura_version<5.0:* [Dış Duvar Çakışmalarını Dengele (Compensate Outer Wall Overlaps)](../shell/travel_compensate_overlapping_walls_0_enabled.md) ayarını kapatın. Bu ayar farklı akış hızlarında ekstra hareket komutları üretir; kapatınca duvardaki komut sayısı azalır.-->

Nozulun duraksaması (Anakartın yetişememesi)
----
Nozul dış duvarı basarken anlık duraksamalar yapıyorsa, büyük ihtimalle yazıcının işlemcisi yeni hareket komutlarını işlemek için bekliyordur. Yazıcı anakartı step motorların zamanlamasını kaçırmamak için önden işlenmiş komutları bir tampon bellekte tutar. Bu bellek boşalırsa (buffer underrun) nozul duraklar ve durduğu noktaya plastik sızdırıp topak bırakır.

Bunu engellemek için G-code dosya yoğunluğunu azaltmanız gerekir:
* [Maksimum Çözünürlük (Maximum Resolution)](../meshfix/meshfix_maximum_resolution.md) değerini artırın; böylece Cura çok sayıda kısa parça yerine daha uzun düz çizgi segmentleri üretir.
* [Maksimum Sapma (Maximum Deviation)](../meshfix/meshfix_maximum_deviation.md) ayarını artırın; orijinal hattan biraz daha fazla sapmaya izin vererek gereksiz komut sayısını iyice azaltır.
<!--if cura_version<5.0:* [Dış Duvar Çakışmalarını Dengele (Compensate Outer Wall Overlaps)](../shell/travel_compensate_overlapping_walls_0_enabled.md) ayarını kapatın. Dış duvar diğer dış duvarlarla çakıştığında çizgi kalınlığını değiştirmek için ekstra hareket komutu üretir; kapatınca komut yükü azalır ancak o kısımlarda fazla plastik basma ve yine topaklanma riski oluşabilir.-->
* [Dış duvar baskı hızını](../speed/speed_wall_0.md) biraz düşürün; komutların işlenme temposu yavaşlar ve işlemci rahatça yetişir.

Boşta geçişlerin (Travel) duvarı kesmesi
----
Cura normalde dış duvarların üzerinden geçmemeye çalışsa da bazen bu kaçınılmaz olur. Nozul ucunda sızmış bir miktar plastik varken dış duvarı kesip geçerse, ucundaki plastik duvara sıyrılır ve orada topak bırakır.

Bu durumu önlemek için şu ayarları düzenleyin:
* [Parça içinden gezme (Combing)](../travel/retraction_combing.md) ayarının açık olduğundan emin olun; böylece nozul duvarları kesmek yerine etrafından dolaşır.
* [Z Kaldırma (Z Hop)](../travel/retraction_hop_enabled.md) ayarını açın. Nozul duvar üzerinden geçmek zorundaysa kafayı hafifçe yukarı kaldırır; sızan plastik dış duvara değil, iniş yaptığı iç dolgu veya üst/alt yüzeye bırakılır.
* [Duvar basım sırasını iyileştirme (Optimize Wall Printing Order)](../shell/optimize_wall_printing_order.md) ayarının açık olduğundan emin olun; gereksiz boşta geçişleri azaltarak dış duvardan geçme ihtimalini düşürür.

Nozul içinde biriken basınç
----
Yazıcı gerektiğinden fazla filament basıyorsa akış düzensizleşir. Biriken bu basınç özellikle havada kalan eğim (overhang) gibi dar köşelerde aniden dışarı patlayarak büyük bir topak bırakır; ardından da basıncın azalmasıyla sönümlenen bir çizgi izi görülür.

Bu durumu azaltmak için şu ayarları deneyebilirsiniz:
* [Duvar çizgi genişliğini](../resolution/wall_line_width.md) biraz düşürün; nozul içindeki genel basıncı rahatlatır.
* [Dış Duvar İçeri Çekme (Outer Wall Inset)](../shell/wall_0_inset.md) değerini azaltın. Bu ayar dış duvarı yanındaki iç duvara doğru bastırarak parçayı sağlamlaştırır ama aynı zamanda nozul içindeki basıncı da yükseltir.

Filamentin nem kapması
----
Makara açıkta beklerken nem çektiyse, filamentteki su sıcak nozulun içinde kaynama noktasının üstüne çıkıp buhar patlaması yapar. Bu minik patlama erimiş plastiği dışarı savurarak yüzeyde pütür ve topak izi oluşturur.

Katman birleşim izleri (Seam)
----
Her katmanda dış duvarın başlayıp bittiği noktada bir birleşim izi oluşur. Görünümü benzese de bu aslında topaklanma değildir. Bu izi azaltmak için [katman birleşim izi (dikiş izi)](seam.md) makalesine göz atabilirsiniz.

Eğer [Z Dikiş Hizalaması (Z Seam Alignment)](../shell/z_seam_type.md) ayarı "Rastgele (Random)" seçiliyse dikiş izleri modelin dört bir yanına dağılır ve birebir topaklanma gibi görünür. Bu ayarı değiştirerek birleşim izlerini köşelere saklayabilirsiniz.
