Sarkma (Sagging)
====
3D yazıcılar erimiş plastiği katman katman üst üste sererek baskı alır. Altında tutunacak bir katman olmayan yerlere basılan yumuşak plastik aşağı doğru sarkar; buna sarkma (sagging) denir.

![Havada kalan kısımlarda sarkma](../../../articles/images/sagging.jpg)

Sarkma olduğunda havada kalan eğimli kısımların altı tel tel ve dağınık görünür. Plastik, modelin olması gereken düz yüzeyini takip etmek yerine aşağı düşer. Çok ileri durumlarda alt yüzey o kadar bozulur ki parçanın iç dolgusu veya boşluğu dışarıdan görünür hâle gelir.

Nedenleri
----
Sarkmanın asıl sebebi yerçekimi değil, nozuldan dışarı itilen plastiğin basıncıdır. Bu yüzden yazıcıyı ters çevirseniz ya da yerçekimsiz ortamda baskı alsanız bile sarkma yine görülür. Nozul aşağı baktığı için içindeki basınç, erimiş plastiği doğrudan aşağı iter.

Normalde nozul içindeki bu basınç gerekir; çünkü plastik, nozul ile alt katman (veya baskı tablası) arasına sıkıştırılarak geniş ve düz bir çizgi hâlinde yayılır. Ancak bir önceki katmanda altında basılı bir şey yoksa plastiği karşılayıp düzleştirecek bir zemin olmaz ve akıtılan plastik aşağı doğru fazla itilir.

Köprüleme (Bridging)
----
Havada kalan kısımları düzeltmenin bir yolu, boşluktan atlama yani köprüleme (bridging) davranışını iyileştirmektir. Amaç; nozuldan itilen plastik basıncını düşürmek, plastiği daha kıvamlı tutmak, daha hızlı soğutup dondurmak ve desteklenmeyen çizgi mesafesini kısaltmaktır.

Cura'da köprülemeyi iyileştirmek için pek çok ayar vardır. Özellikle [köprüleme ayarlarını](../experimental/bridge_settings_enabled.md) açtığınızda hem yeni seçenekler görünür hâle gelir hem de boşluktan geçen bölgeler için baskı değerleri otomatik olarak daha uygun hâle getirilir.

Sarkmayı azaltmak için köprüleme tarafında şunları deneyebilirsiniz:
* **[Baskı sıcaklığını](../material/material_print_temperature.md) düşürün:** Plastik daha koyu kıvamda akar ve aşağı doğru daha az sarkar.
* **[Katman yüksekliğini](../resolution/layer_height.md) veya [çizgi genişliğini](../resolution/line_width.md) azaltın:** Nozuldan çıkan plastiğin basıncı düşer. Ayrıca çizgiler daha ince olduğu için daha az ısı taşır ve soğutma fanları plastiği çok daha hızlı dondurur.
* **[Baskı hızını](../speed/speed_print.md) düşürün:** Yine nozul basıncını azaltır ve fanların aynı noktaya daha uzun süre üflemesini sağlayarak plastiğin havada donmasını kolaylaştırır. Köprüleme ayarları açıksa hızı sadece köprü bölgeleri için de kısabilirsiniz: Eğimli çıkıntılar için [köprü duvar hızını](../experimental/bridge_wall_speed.md), tamamen yatay boşluklar için ise [köprü yüzey hızını](../experimental/bridge_skin_speed.md) düşürmek çok etkilidir. Tam yatay olmayan eğimli duvarlar için ayrıca [havada kalan duvar hız faktörünü](../experimental/wall_overhang_speed_factor.md) kullanabilirsiniz.
* **[Akış oranını (Flow)](../material/material_flow.md) biraz kısın:** Çizgi genişliğini azaltmaya benzer şekilde basıncı ve ısı yükünü düşürür, plastik daha çabuk katılaşır. Bunu sadece köprülerde, [duvarlar](../experimental/bridge_wall_material_flow.md) veya [üst/alt yüzeyler](../experimental/bridge_skin_material_flow.md) için ayrı ayrı ayarlayabilirsiniz. Ancak geniş alanlarda akışı fazla kısmak yüzeyde boşluklara ve pürüzlü bir görüntüye yol açabilir; yine de ölçü doğruluğunu artırır.
* **[Fan hızını](../cooling/cool_fan_speed.md) artırın:** Plastiği havadayken hızla soğutup dondurur, aşağı sarkmasına fırsat vermez.
* **Duvarları [içten dışa](../shell/outer_inset_first.md) basın:** Böylece en dıştaki duvar sırası yanındaki iç duvara yaslanarak tutunur ve aşağı düşmez. Bu yöntem özellikle dar bir [dış duvar çizgi genişliğiyle](../resolution/wall_line_width_0.md) çok iyi sonuç verir.

Destek (Support)
----
![Destek yapısı modeli alttan tutar](../../../articles/images/support_enable.png)

Havada kalan kısımları temiz basmanın en garantili yolu altlarına destek (support) atmaktır. Baskı bitip plastik sertleştikten sonra bu destekler kırılıp çıkarılır. Alan ne kadar büyük olursa olsun sarkmayı önlemede çok başarılıdır; ancak baskı süresini ve filament harcamasını artırır, ayrıca desteğin temas ettiği yerde iz bırakır.

<!--if cura_version >= 4.7-->Cura, [Destek Yapısı (Support Structure)](../support/support_structure.md) ayarıyla iki farklı destek tipi sunar: standart "Normal" ve "Ağaç (Tree)" destek. Normal destek genelde sarkmayı engellemede daha güçlüdür ama alt yüzeyde biraz daha dalgalı iz bırakabilir. Ağaç destek ise çizgilerin azıcık daha fazla sarkmasına izin verse de alt yüzeyi daha dengeli ve düzgün çıkarır.<!--endif-->
<!--if cura_version < 4.7:Cura iki farklı destek tekniği sunar: [destek açıkken](../support/support_enable.md) kullanılan standart "alan desteği" ve [ağaç desteği açıkken](../experimental/support_tree_enable.md) oluşan ağaç tipi destek. Standart yöntem sarkmayı önlemede genelde daha etkilidir ama alt yüzeyde biraz daha pürüzlü iz bırakabilir. Ağaç destek ise tellerin azıcık daha sarkmasına izin verse de daha dengeli bir alt yüzey verir.-->

Cura desteğin nereye koyulacağını otomatik hesaplar; çoğu modelde bu yeterlidir ama bazen gereğinden az veya fazla destek atabilir. İhtiyaca göre şu ayarlarla destekleri ince ayarlayabilirsiniz:
* **[Sarkma açısını (Support Overhang Angle)](../support/support_angle.md) ayarlayın:** Ne kadar eğimli yerlere destek atılacağını belirler. Hazırlama (Prepare) ekranında kırmızı boyanan havada kalma riski taşıyan yerlerin desteklendiğinden emin olun. Açıyı düşürdükçe daha çok yere destek atılır; sarkma azalır ama baskı süresi, filament sarfiyatı ve yüzey izi artar.
* **[Destek Yerleşimini (Support Placement)](../support/support_type.md) seçin:** Sadece baskı tablasından yükselen destekler için "Touching Buildplate" kullanabilirsiniz. Ancak parçanın kendi üzerine denk gelen havada kalmış çıkıntılar varsa "Everywhere" seçmek kötü sarkmaları engeller.
* **[Minimum Destek Alanını (Minimum Support Area)](../support/minimum_support_area.md) kontrol edin:** Bu değer yüksekse Cura ince ve küçük destek parçalarını silip yok sayabilir.
* **Destek Engelleyici (Support Blocker) aracını kullanın:** Sahneye küpler yerleştirip istemediğiniz yerlerde destek çıkmasını engelleyebilirsiniz. Hatta bu küpleri seçip "Model Başına Ayarlar (Per Model Settings)" içinden "Destek olarak bas" diyerek tam istediğiniz noktaya özel destek oluşturabilir, isterseniz kendi tasarladığınız destek modelini bile sahneye alıp destek gibi bastırabilirsiniz.

Destek kullanılsa bile modelin altı yine çok az sarkabilir. Desteğin baskıdan sonra kolayca ayrılabilmesi için model ile destek arasında belirli bir [dikey boşluk (Support Z Distance)](../support/support_z_distance.md) bırakılır. Plastik bu boşluk kadar aşağı inip desteğe oturur. Bu mesafeyi azaltırsanız sarkma azalır ama desteği sökmek zorlaşır. Suda eriyen ya da ana filamente yapışmayan özel destek filamentleri kullanıyorsanız Z mesafesini iyice düşürüp sarkmayı neredeyse sıfırlayabilirsiniz. Ayrıca [destek çizgileri arasındaki mesafeyi](../support/support_line_distance.md) daraltmak da aradaki sarkmaları azaltır; fakat baskıyı uzatır ve desteğin temizlenmesini zorlaştırır.

Modeli veya Duruşunu Düzenlemek
----
Modeli değiştirme ya da açısını çevirme şansınız varsa, köprüleme veya destekle uğraşmaktan çok daha temiz sonuç alırsınız. En iyi çözüm, havada kalan yüzeyleri tasarımdan veya yönlendirmeden kaynaklı olarak ortadan kaldırmaktır.

![Bu yönlendirme ile parça çok az destekle basılabilir](../../../articles/images/support_minimise_overhang.png)

Bunun en pratik yolu modeli döndürmektir. Yazıcınız 45 derecelik açıları sarkmadan basabiliyorsa, dik ve yatay iki parçadan oluşan bir modeli yatırıp iki adet 45 derecelik eğime dönüştürebilirsiniz; dikey yüzey kalitesinden çok az ödün verseniz de yatay kısımdaki sarkmayı tamamen önlersiniz. Yine de tablayla temas eden alanı çok küçültmemeye dikkat edin, yoksa parça tabladan kalkıp baskıyı bozabilir.

Keskin alt çıkıntılara pah (chamfer) kırmak da çok az ekstra plastikle sarkmayı azaltır. Cura'nın [Sarkmaları Basılabilir Yap (Make Overhang Printable)](../experimental/conical_overhang_enabled.md) ayarı bunu otomatik yaparak çıkıntıların altına modele bütünleşik eğimli pahlar ekler. Bu sayede sonradan sökülecek destek yerine parçanın kendi gövdesiyle bütünleşen, hem daha şık hem daha sağlam hem de daha tasarruflu bir baskı elde edersiniz.

Genel kural olarak, 3D baskı için parça tasarlarken havada kalan çıkıntılardan mümkün olduğunca kaçının. Parçanın şekli buna izin vermiyorsa, modeli birkaç parçaya bölüp bastıktan sonra birleştirmeyi düşünebilirsiniz.
