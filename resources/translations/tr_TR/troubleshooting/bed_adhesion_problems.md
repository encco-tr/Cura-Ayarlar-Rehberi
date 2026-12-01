Tablaya Yapışma Sorunları (Bed Adhesion Problems)
====
3D baskılarda en sık karşılaşılan arızalardan biri, baskı devam ederken parçanın tabladan kopup yerinden oynamasıdır. Parça yerinden kurtulduğunda tabla üzerinde spagetti gibi dağılmış filament yığınları görürsün; biraz şanslıysan sadece hafif bir [katman kayması (Layer Shift)](layer_shift.md) olur ama her iki durumda da o baskı çöpe gider.

Tablaya Tutunma Yöntemleri
----
Cura, parçanın tablaya daha sıkı tutunması için farklı yöntemler sunar. [Tabla Yapışma Türü (Build Plate Adhesion Type)](../platform_adhesion/adhesion_type.md) ayarından şu seçeneklerden birini belirleyebilirsin:
* **Tutunma kenarlığı (Brim):** En yaygın yöntemdir. Parçanın taban çevresine ince bir şerit örerek yüzey alanını büyütür ve parçanın tablaya çok daha sağlam yapışmasını sağlar.
* **Alt taban (Raft):** Tüm parçanın altına geniş bir tabaka basar. Büyük yüzey alanı sayesinde tablaya sıkıca tutunur; parça da aynı malzemeden basılan bu alt tabana yapıştığı için yerinden oynamaz.
* **Etek çizgisi (Skirt):** Parçaya temas etmez, sadece etrafında bir çerçeve çizgisi çeker. Baskı başlamadan önce nozul içindeki filament akışını düzene sokar; böylece ilk katmanda eksik filament basma yüzünden yapışma bozulmaz.
* **Yok (None):** Ekstra hiçbir tutunma çizgisi basmaz. Süreden ve filamentten tasarruf sağlar, taban kenarındaki izleri de önler. Ancak yazıcının baskı öncesi nozulu temizleyip akışı hazırlayan ayrı bir yöntemi (örneğin temizleme haznesi gibi) yoksa kullanma.

Doğrudan yapışmayı artırmak için tasarlandıklarından en etkili çözümler **tutunma kenarlığı (Brim)** ve **alt taban (Raft)** yöntemleridir; orta ve büyük boy baskıların çoğunda bunlardan birine ihtiyaç duyarsın.

* **Tutunma kenarlığı (Brim) kullanıyorsan:** Tutunmayı artırmak için [kenarlık genişliğini](../platform_adhesion/brim_width.md) büyütebilirsin. Ayrıca [desteklerin iç kısmına](../support/support_brim_enable.md), [temizleme kulesine (Prime Tower)](../dual/prime_tower_brim_enable.md), [model ile destek arasına](../platform_adhesion/brim_replaces_support.md) ve modelin [iç deliklerinin kenarlarına](../platform_adhesion/brim_outside_only.md) da tutunma kenarlığı ekleyebilirsin.
* **Alt taban (Raft) kullanıyorsan:** Yapışmayı güçlendirmek için [alt taban taşma payını (Raft Margin)](../platform_adhesion/raft_margin.md) artırabilirsin. Katmanların hizalanması gerektiği için alt taban her zaman tüm baskının altına basılır. Eğer model bu alt tabana yeterince tutunmuyorsa aradaki [boşluk mesafesini (Raft Air Gap)](../platform_adhesion/raft_airgap.md) azaltmayı veya [alt tabanın taban çizgi genişliğini](../platform_adhesion/raft_base_line_width.md) artırmayı dene.

Kenarların Kalkmasını (Warping) Önleme
----
Parçanın köşeleri kıvrılıp havaya kalkıyorsa tablaya değen alan hızla küçülür ve parça kopar. Detaylar için [köşe kalkması (Warping)](warping.md) yazısına göz atabilirsin; özetle şu ayarlar işini görür:
* [İlk Katman Alt Yüzey Desenini](../top_bottom/top_bottom_pattern_0.md) iç içe halkalar (Concentric) yap.
* [Tabla Sıcaklığını](../material/material_bed_temperature.md) bir miktar düşür, varsa [kabin içi sıcaklığını](../material/build_volume_temperature.md) artır.
* Modeli düzenleyip ilk katmandaki keskin dış köşeleri azalt.

Tabla Ayarı (Kalibrasyon)
----
Yapışma sorunlarının bir diğer büyük sebebi tablanın tam düz (terazide) olmamasıdır. Cura, Z=0 konumunda nozulun tablaya tam değdiğini varsayar; oysa tablalar eğilebilir, zamanla kayabilir veya ortası bombeli olabilir. Nozul ile tabla arasındaki boşluk her yerde eşit değilse iki sorun çıkar:
* **Tabla çok yakınsa:** Plastik sıkışıp fazla filament basar ve yüzeyde topaklar oluşur; nozul bir sonraki geçişte bu topaklara çarpıp parçayı tabladan sökebilir.
* **Tabla çok uzaksa:** Filament tablaya yeterince bastırılamaz (eksik akış), bu yüzden çizgiler yüzeye tutunamaz ve kalkar.

Otomatik tabla seviyeleme sensörü (ABL) olan yazıcılar tabladaki eğimi yazılım tarafında telafi eder. Bu işlem nozulu tablaya yaklaştırsa da aşırı eğik bir tablada parçanın tabanının yamulmasına veya tüm modelin hafifçe eğik çıkmasına yol açabilir. Yazıcında sensör yoksa Cura üzerinden şu ayarlarla toleransı artırabilirsin:
* [İlk Katman Yüksekliğini](../resolution/layer_height_0.md) artır. Bu ayar tabla ayarındaki ufak hataları affeder ve plastiğin tablaya daha güçlü bastırılmasını sağlar.
* [İlk Katman Boşta Hareket Hızını](../speed/speed_layer_0.md) düşür. Böylece nozul baskı yapmadan gezerken az önce serdiği çizgileri tabladan sürükleyip koparmaz.
* Benzer şekilde [İlk Katman İvmesini](../speed/acceleration_layer_0.md) ve [İlk Katman Köşe Dönüş Sertliğini (Jerk)](../speed/jerk_layer_0.md) azalt. Bu, düzensiz filament akışına yol açan titreşimleri keser.
* [Yavaş Katman Sayısını](../speed/speed_slowdown_layers.md) artır. İlk birkaç katman yavaş basılırsa hızlı hareketlerin alt katmanları yerinden sökme riski azalır.

Diğer Pratik Cura Ayarları
----
Standart yöntemler yetmediğinde şu ince ayarlar da parçayı tablaya kilitler:
* [İlk Katman Çizgi Genişliğini](../resolution/initial_layer_line_width_factor.md) artır; filamenti tablaya daha geniş ve güçlü bastırarak tutunmayı artırır.
* [İlk Katman Baskı Sıcaklığını](../material/material_print_temperature_layer_0.md) yükselt; daha akışkan eriyen plastik tabla yüzeyine daha iyi yayılır.
* Sıcaklığı artırmak gibi, [İlk Katman Fan Hızını](../cooling/cool_fan_speed_0.md) düşürüp [fanın tam hıza çıkma yüksekliğini](../cooling/cool_fan_full_at_height.md) artırabilirsin; böylece ilk katman daha geç soğuyup tablaya daha iyi tutunur.
* [İlk Katman Hızını](../speed/speed_layer_0.md) ve [İlk Katman Baskı Hızını](../speed/speed_print_layer_0.md) düşür. Yavaş giden sıcak nozul, plastiği daha uzun süre sıcak tutup yüzeye iyice yapıştırır.

Tabla Yüzeyi ve Fiziksel İpuçları
----
Ayarlar kadar tablanın kendisi de kritiktir. İyi bir baskı tablası şu üç şarta uymalıdır:
* **Tertemiz olmalı!** Parmak izinden bulaşan yağ ve toz yapışmanın baş düşmanıdır. Tablayı sıcak suyla (ve gerekirse bulaşık deterjanıyla) yıkamak çok işe yarar; baskı öncesi izopropil alkol ve mikrofiber bezle silmek ise en temiz yoldur.
* **Düzgün ayarlı olmalı!** Tabla çok yakın olursa akış bozulup nozulun takılacağı tümsekler oluşur; çok uzak kalırsa filament yüzeye basılamaz. Tabla altındaki ayar tekerleklerini kullanarak dört köşeyi ve ortayı nozulla aynı mesafeye getir.
* **Hafif pürüzlü olmalı!** Ayna gibi pürüzsüz yüzeyler yerine buzlu cam veya eloksallı metal gibi hafif dokulu yüzeyler tutunma alanını ciddi şekilde artırır.

Cam, akrilik, alüminyum, çelik veya eloksallı alüminyum gibi her tabla malzemesi farklı filamentlerle farklı tepki verir. Plastik bazlı yüzeyler filamentle kimyasal olarak bağ kurarken diğerleri mikro pürüzlerle mekanik tutunma sağlar.

Hangi tablayı kullanırsan kullan, yapışmayı artırmak için şu ek yöntemlerden de faydalanabilirsin:
* **Katı yapıştırıcı (Stick Glue):** Çabuk kurur ve geride plastiğin kolayca kavrayacağı pürüzlü bir tabaka bırakır.
* **Kağıt maskeleme bandı:** Kağıt dokusu sayesinde pürüzlü bir yüzey oluşturur ve kağıt gibi kabarmadan tablaya dümdüz yapışır. Dış mekan için üretilen kalın maskeleme bantları en iyi sonucu verir.
* **Saç spreyi:** Yapıştırıcıya benzer şekilde tablada ince taneli, pütürlü bir film tabakası oluşturur ve yüzeye eşit dağıtması çok kolaydır.
* **İnce zımpara (500 kum ve üzeri):** Yüzeyi hafifçe pürüzlendirip tutunma alanını büyütür. Fazla aşındırma yaparsan tabla düzgünlüğünü bozarsın, bu yüzden mutlaka çok ince zımpara kullan.
* **Özel yapışma folyoları:** Birçok 3D yazıcı üreticisinin sattığı bu hazır yüzeyler maskeleme bandı mantığıyla çalışır ama çok daha uzun ömürlüdür; bazıları filamentle kimyasal bağ kurarak ekstra tutunma sağlar.
