İlk Katmanın Tabana Yayılması - Fil Ayağı (Elephant's Foot)
====
Bazen baskının en alt kısmı parçanın geri kalanından biraz daha geniş çıkar ve tabanda dışa taşan bir dudak oluşturur. Filin ayağının yere basarken genişlemesine benzediği için buna "fil ayağı" (elephant's foot) denir.

Fil ayağı görüntüsüne yol açan birbirinden tamamen farklı sebepler vardır ve her birinin çözümü ayrıdır. Bu rehber gerçek nedeni bulup sorunu çözmenize yardımcı olur.

![Alt yüzey katmanlarının çekme farkından kaynaklanan fil ayağı izi](../../../articles/images/elephants_foot.jpg)

Tam temizlenmemiş tutunma kenarlığı (Brim)
----
Bazen fil ayağı sandığınız çıkıntı, elinizle koparırken tam temizlenmemiş tutunma kenarlığı (Brim) artığıdır. Brim çizgisi normal duvarın hemen bitişiğinden çıktığı için elle koparıldığında tabanda ince bir dudak kalabilir. En temiz çözüm, keskin bir maket bıçağı veya çapak alma aletiyle alt kenarı sıyırmaktır.

Modelin taban alanı çok küçük değilse [tabla yapışma yöntemini](../platform_adhesion/adhesion_type.md) etek çizgisine (Skirt) çevirebilirsiniz. Tablaya tutunmada sorun yaşarsanız Brim yerine [İlk Katman Alt Yüzey Deseni (Initial Layer Bottom Pattern)](../top_bottom/top_bottom_pattern_0.md) ayarını "eş merkezli (concentric)" yaparak tutunmayı artırmayı deneyin.

Çekme ve çarpılma (Warping)
----
Gerçek fil ayağının en yaygın sebebi soğuma kaynaklı çekmedir. Plastik soğurken hafifçe büzülür; ancak en alttaki katmanlar şu nedenlerle büzülemez ve üst katmanlar içeri doğru çekince alt kısım dışarıda kalır:
* Alt katman esnemeyen baskı tablasına yapışıktır.
* Tabla tarafından ısıtıldığı için üst katmanlar kadar soğuyup büzülemez.
* Tabanda arkasını dolduran solid alt yüzey vardır (üst katmanlarda ise daha esnek iç dolgu bulunur).

Detaylar için [çarpılma (warping) sorun giderme yazısına](warping.md) bakabilirsiniz. Bu soruna özel olarak şunları deneyebilirsiniz:
* [Duvar kalınlığını](../shell/wall_thickness.md) artırın; iç dolgunun yanındaki duvarların içeri doğru çekmesini azaltır.
* [Tabla sıcaklığını](../material/material_bed_temperature.md) biraz düşürün; böylece ilk katman da üsttekiler kadar çekebilir ve aşırı sıcaktan dolayı plastiğin yumuşayıp tabana yayılması engellenir.
* [Alt yüzey kalınlığını](../top_bottom/bottom_thickness.md) artırarak büzülme farkını daha yumuşak bir geçişe yayın. Hatta alt yüzey kalınlığını çok yüksek tutarak parçayı tamamen dolu basmak bu çekme farkını sıfıra indirir.
<!--if cura_version>=5.0-->* Parça içindeki gerilimi azaltmak için [duvar basım yönünü her katmanda değiştirin (Alternate Wall Directions)](../experimental/material_alternate_walls.md).<!--endif-->

Tabla kalibrasyonu (Nozulun tablaya çok yakın olması)
----
İlk katman basılırken nozul tablaya gereğinden fazla yakınsa plastik yana doğru ezilerek taşar ve fil ayağına neden olur.

Yazıcınızın kullanım kılavuzuna göre tabla ayar vidalarından veya Z-offset ayarından yüksekliği düzeltin. Etek çizgisi (Skirt), Brim veya alt taban (Raft) basılırken ilk katman ne aşırı ince ezilmiş ne de boşluklu kalacak şekilde pürüzsüz oturana kadar ince ayar yapın.

Cura içinden telafi etmek için [ilk katman akış oranını](../material/material_flow_layer_0.md) biraz kısabilir ya da [İlk Katman Çizgi Genişliğini](../resolution/initial_layer_line_width_factor.md) düşürerek dışa taşmayı engelleyebilirsiniz.

Camsı geçiş sıcaklığının üstünde ezilme
----
Çok küçük parçalarda, bir önceki katman henüz tam katılaşmadan nozul üzerine yeni sıcak katmanı bastırabilir. Nozul plastiği ciddi bir kuvvetle ittiği için yumuşak kalan alt katman ezilip yanlara doğru yayılır. Bunu çözmek için alt katmanın bir sonraki gelmeden sertleşmesini sağlamanız gerekir:

* Plastiğin daha az soğumaya ihtiyaç duyması için [ilk katman baskı sıcaklığını](../material/material_print_temperature_layer_0.md) düşürün.
* Isıyı tablaya daha hızlı verip soğuması için [ilk katman tabla sıcaklığını](../material/material_bed_temperature_layer_0.md) düşürün. 3D yazıcı filamentleri [camsı geçiş sıcaklığı (Tg)](https://en.wikipedia.org/wiki/Glass_transition#Transition_temperature_Tg) denen belirli bir noktada hızla katılaşır; filamentin teknik veri sayfasından bu değeri kontrol edip tabla sıcaklığını bunun çok üstünde tutmayın.
* Plastiği hızlı soğutmak için [ilk katman fan hızını](../cooling/cool_fan_speed_0.md) artırın ve ilk birkaç katmanda soğutmayı sürdürmek için [Normal Fan Hızına Ulaşma Yüksekliği (Regular Fan Speed At Height)](../cooling/cool_fan_full_at_height.md) ayarını yükseltin.
* İlk katman basıldıktan sonra soğumaya vakit kalması için [ilk katman baskı hızını](../speed/speed_layer_0.md) düşürün.
* [Minimum katman süresini](../cooling/cool_min_layer_time.md) artırın. Bu ayar her katmanın üstüne yenisi gelmeden önce yeterince soğumasını garanti eder ve [maksimum fan hızının](../cooling/cool_fan_speed_max.md) devreye girmesini sağlar. Yukarıdaki hız ve fan ayarlarını tek başına pratik şekilde birleştirir; ancak sadece ilk katmanı değil tüm baskıyı etkileyeceğini unutmayın.

Nedenden bağımsız genel çözümler
----
Sorunun kaynağı ne olursa olsun fil ayağını tamamen ortadan kaldırmak için şu yöntemleri kullanabilirsiniz:
* [Alt taban (Raft)](../platform_adhesion/adhesion_type.md) kullanın; parçayı tabladan yukarı kaldırır, tabla sıcaklığının ve aşırı yapışmanın yol açtığı yayılmayı önler, ayrıca Brim ihtiyacını da ortadan kaldırır.
* [İlk Katman Yatay Genişletme (Initial Layer Horizontal Expansion)](../shell/xy_offset_layer_0.md) değerini düşürün (gerekirse eksi bir değer verin); ilk katmanı içeri doğru çekerek fil ayağını doğrudan telafi eder.
