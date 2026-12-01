Tabla Sıcaklığı (Build Plate Temperature)
====
Isıtmalı baskı tablasına sahip yazıcılarda, baskı boyunca tablanın kaç dereceye ısıtılacağını ayarlar.

- **Doğru sıcaklıkta tutmanın faydası:** Tablaya temas eden plastiği hafif yapışkan ve yumuşak tutar. Bazı filamentler katılaşırken kristal yapı oluşturup ciddi şekilde çekme yapar; sıcak tabla plastiği donma noktasının hemen üzerinde tutarak bu çekmeyi önler ve parçanın tablaya sağlam yapışmasını sağlar.
- **Çok yüksek ayarlarsanız:** Tablaya değen alt katman fazla yumuşak kalıp ezilir ve [ilk katmanın tabana yayılmasına (fil ayağı)](../troubleshooting/elephants_foot.md) yol açar. Bunu [İlk Katman Yatay Genişletme](../shell/xy_offset_layer_0.md) ile telafi edebilirsiniz ama ölçü hassasiyeti biraz bozulur. Ayrıca sıcak tabla ile modelin soğuyan üst kısımları arasında sıcaklık farkı büyüdüğü için üst katmanlar büzüştükçe köşelerden [kalkma ve çarpılma](../troubleshooting/warping.md) görülebilir.
- **0 derece yaparsanız:** Cura, G-koda tabla sıcaklığını değiştiren komut yazmaz; ısıtmalı tablası olmayan yazıcılarda cihaz yazılımının (firmware) şaşırmasına yol açabilir.

**Bir malzeme profilinde tabla sıcaklığını değiştirdiğinizde aslında [Varsayılan Tabla Sıcaklığı](default_material_bed_temperature.md) ayarı değişir. Normalde Tabla Sıcaklığı bu varsayılan değerle aynıdır, ancak seçtiğiniz kalite profili sıcaklığa küçük dokunuşlar yapabilir. Baskıda gerçekten kullanılan değer bu Tabla Sıcaklığı ayarıdır.**
