Eksik Filament Akışı (Underextrusion)
====
3D baskıda en sık karşılaşılan sorunlardan biri, yazıcının sağlam ve dolgun bir parça basmaya yetecek kadar plastik akıtamamasıdır. Nozuldan olması gerekenden az filament çıktığında bu duruma eksik filament akışı (Underextrusion) denir.

![İç dolgusu dışarıdan bile görülebilen aşırı derecede eksik filament akışı örneği](../../../articles/images/underextrusion.jpg)

Bu sorun baskıda kendini farklı şekillerde gösterebilir:
* En ağır durumda parça sünger gibi kırılgan olur ve dışarıdan bakınca iç yapısı bile görünür.
* Bazen hatlar çok ince kaldığı için yan yana gelen çizgiler birbirine yapışmaz.
* Hafif durumlarda ise sadece üst yüzeyde minik delikler veya duvar sıralarında küçük çatlaklar olarak ortaya çıkar.

Eksik akışın arkasında çok farklı sebepler yatabilir. Aşağıda en yaygın nedenleri ve nasıl çözeceğinizi adım adım bulabilirsiniz.

Nozul tıkanması
----
Yazıcınız düne kadar tertemiz basıyorken hiçbir ayarı değiştirmeden birden eksik basmaya başladıysa, sorun büyük ihtimalle filament itme yolunda, özellikle de en hassas nokta olan nozuldadır.

Nozul tıkanması her 3D yazıcının başına gelir. Filamentin içindeki erimeyen toz ve kir parçaları nozula sıkışabilir ya da plastik aşırı yüksek sıcaklıkta uzun süre bekleyip nozul içinde yanarak sertleşebilir. Bu sertleşmiş artık eriyip akmaz; mecburen dışarı çıkarmanız gerekir.

Bunun için en pratik iki yöntem vardır:
* **Akupunktur iğnesi ile itme:** İnce bir nozul temizleme iğnesiyle alttan girip tıkanıklığı açmayı deneyebilirsiniz.
* **Soğuk çekme (Atomic Pull) yöntemi:** En etkili temizlik yoludur. Mümkünse yüksek sıcaklıkta eriyen en az 50 cm'lik bir filament alın. Nozulu bu filamentin erime sıcaklığına ısıtın (örneğin PLA için 190°C) ve pense yardımıyla alttan biraz plastik akana kadar filamenti bastırın. Ardından filamenti aşağı doğru bastırmaya devam ederek nozulu malzemenin yumuşama sınırına kadar soğutun (PLA için yaklaşık 60°C). Tam bu sıcaklığa gelmek üzereyken filamenti tek seferde hızlıca yukarı çekin. Çıkan ucunda siyah yanık artıklar varsa o kısmı kesip uç tertemiz çıkana kadar işlemi tekrarlayın.

İtici dişlinin (Ekstrüder) filamenti kaçırması
----
Bazen filament itici mekanizma, filamenti nozula doğru yeterince sıkı tutamaz ve iterken kaydırır. Baskı sırasında birkaç saniyede bir "tık" diye hafif bir atlama sesi duyuyorsanız dişli filamenti kaçırıyor demektir.

Çoğu itici mekanizmada baskı yayını sıkan bir ayar vidası bulunur:
* Yay çok gevşekse filament kayar ve eksik akış olur; vidayı biraz sıkın.
* Vidayı gereğinden fazla sıkarsanız da sürtünme artar, dişli filamenti kemirip tıraşlar hatta kırabilir; ayarını tam kararında tutun.

Filament çapının tutarsız olması
----
Kaliteli filamentlerde pek görülmez ama özellikle ucuz filamentlerin bazı kısımları olması gerekenden ince üretilmiş olabilir. Çapın sadece 50 µm (0,05 mm) bile sapması baskıdaki akışı gözle görülür şekilde bozar.

Kumpasla filamentin dişli tarafından ezilmemiş farklı yerlerinden çapını ölçün. Gerçek çap 1,75 mm'den belirgin şekilde farklıysa, Cura'nın malzeme yöneticisinden filament çapını ölçtüğünüz değere göre güncelleyin (hazır bir malzeme profili kullanıyorsanız önce kopyasını oluşturmanız gerekir). Cura böylece itici hızını yeni çapa göre otomatik dengeler.

Malzemenin yeterince eriyememesi
----
Yazıcınız mekanik olarak kusursuz olsa bile baskı ayarlarının kullandığınız filamente uygun olması gerekir. Burada en kritik ayar sıcaklıktır:
* **Sıcaklık düşükse:** [Yazdırma sıcaklığı (Printing Temperature)](../material/material_print_temperature.md) az geldiğinde plastik koyu kıvamlı kalır ve nozuldan zor akar. Üstüne bir de hız yüksekse malzeme erimeye fırsat bulamaz. Ayrıca PVA veya Naylon gibi havadaki nemi çeken filamentler basılırken içlerindeki nem buharlaşıp plastiği soğutur; bu yüzden açıkta kalmışlarsa biraz daha yüksek sıcaklık isterler.
* **Sıcaklık çok yüksekse:** Plastik nozul içinde yanıp bozulabilir ve tıkanmaya yol açar. Ayrıca ısı yukarı doğru tırmanıp filamentin daha üst kısımlarda yumuşamasına ve boru içinde sıkışmasına neden olur. En doğrusu makaranın üzerindeki sıcaklık aralığına uymaktır.
* **Soğutma fanı fazla açıksa:** [Fan hızı (Fan Speed)](../cooling/cool_fan_speed.md) çok yüksek olduğunda nozul ucu gereğinden fazla soğur ve sensörün gösterdiğinden daha soğuk kalır. Özellikle Polikarbonat gibi yüksek sıcaklık isteyen malzemelerde fanı kısmak gerekir.
* **Baskı hızı çok yüksekse:** [Yazdırma hızını (Print Speed)](../speed/speed_print.md) düşürmek, plastiğin nozul içinde erimesine daha fazla zaman tanır.

Akışın geç başlaması ve ilk dolum
----
İtici mekanizma filamenti ileri ittiği anda plastik hemen nozul ucundan çıkmaz; önce nozul haznesinde basınç oluşması gerekir. Normal akışa ulaşmak doğrudan beslemeli (Direct Drive) yazıcılarda 1 saniye kadar sürerken, Bowden tüplü (uzun borulu) yazıcılarda bu gecikme 10 saniyeyi bile bulabilir. Özellikle bol detaylı ve sık dur-kalk yapılan baskılarda bu gecikme hatların zayıf kalmasına yol açar.

Bunu çözmek için iki yöntem uygulayabilirsiniz:
* **Ön akıtma ve tutunma çizgisi:** Baskı başlamadan önce tablanın köşesine küçük bir plastik çizgisi veya damlası bastırarak hazneyi doldurun. Ayrıca modelin etrafına [etek çizgisi veya tutunma kenarlığı (Skirt / Brim)](../platform_adhesion/adhesion_type.md) eklemek, asıl parçaya geçmeden önce nozulun içindeki havayı atıp akışı oturtur.
* **Geri çekme sonrası toparlama:** İpliklenmeyi önlemek için filament geri çekildiğinde akış kesilir. Filamenti tekrar ileri sürerken [geri itme hızını (Retraction Prime Speed)](../travel/retraction_prime_speed.md) biraz düşürmek plastiğin erimesine fırsat verir. İsterseniz [geri çekme sonrası ekstra itme miktarını (Retraction Extra Prime Amount)](../travel/retraction_extra_prime_amount.md) çok az artırarak eksikliği kapatabilirsiniz, ancak bunun ince ayarını tutturmak biraz uğraştırır.

Bölümler arası hız ve akış farklarını eşitleme
----
Eksik akış sadece iç dolgu veya destek gibi belirli yerlerde oluyorsa sebebi ani akış değişimleridir. Baskı kafası bir anda hızlandığında kafa hemen hızlanır ama nozul içindeki basınç aynı hızda yetişemez ve o bölgede eksik basar (yavaşladığında ise tam tersi fazla basar).

* **Yazılım desteği (Firmware):** Marlin'deki [Linear Advance](http://marlinfw.org/docs/features/lin_advance.html) veya Sailfish'teki [JKN Advance](https://www.sailfishfirmware.com/doc/tuning-jkn-advance.html) özellikleri bu basınç gecikmesini önceden telafi eder. Bunların ayarlarını başlangıç G-code'una ekleyebilirsiniz.
* **Kalınlık ve hızları eşitleme:** Bu özellikler yoksa büyük akış sıçramalarından kaçının. Öncelikle [İç Dolgu Katman Kalınlığını (Infill Layer Thickness)](../infill/infill_sparse_thickness.md) ve [Destek Katman Kalınlığını (Support Layer Thickness)](../support/support_infill_sparse_thickness.md) düşürün; çünkü bu ayarlar daha kalın katman basmak için akış hızını katlar.<!--if cura_version>=5.0--> Değişken çizgi genişliklerinde akışı daha dengeli tutmak için [akış eşitleme (Flow Equalization)](../speed/speed_equalize_flow_width_factor.md) ayarını da kullanabilirsiniz.<!--endif-->
* **Tüm yapıların akış hızını yakın tutma:** Bir çizginin akış miktarı; çizgi genişliği, katman kalınlığı, akış yüzdesi ve hızın çarpımıdır. Bu çarpımın şu alanlar için birbirine yakın olmasına dikkat edin:
  * İç dolgu: [katman kalınlığı](../infill/infill_sparse_thickness.md), [çizgi genişliği](../resolution/infill_line_width.md), [akış](../material/infill_material_flow.md) ve [hız](../speed/speed_infill.md)
  * Üst ve alt yüzey: [çizgi genişliği](../resolution/skin_line_width.md), [akış](../material/skin_material_flow.md) ve [hız](../speed/speed_topbottom.md)
  * En dış duvar sırası: [çizgi genişliği](../resolution/wall_line_width_0.md), [akış](../material/wall_0_material_flow.md) ve [hız](../speed/speed_wall_0.md)
  * İç duvar sıraları: [çizgi genişliği](../resolution/wall_line_width_x.md), [akış](../material/wall_x_material_flow.md) ve [hız](../speed/speed_wall_x.md)
  * Destek: [katman kalınlığı](../support/support_infill_sparse_thickness.md), [çizgi genişliği](../resolution/support_line_width.md), [akış](../material/support_material_flow.md) ve [hız](../speed/speed_support.md)
* Duvarlarda [üst üste binen yerleri telafi etme (Compensate Wall Overlaps)](../shell/travel_compensate_overlapping_walls_enabled.md) açıksa, akış yerine hızın ayarlanması için [akış eşitlemeyi (Equalize Filament Flow)](../speed/speed_equalize_flow_enabled.md) mutlaka açın.

Nozul çapının sınırları
----
Küçük bir nozuldan kapasitesinin üzerinde plastik geçirmeye çalışmak da eksik akışa yol açar. Çok yüksek katman kalınlığı, geniş çizgiler ve yüksek hız birleştiğinde plastik fiziksel olarak o delikten zamanında akamaz. Sıcaklığı artırmak plastiği biraz akışkanlaştırıp kurtarabilir ama bir yerden sonra daha büyük bir nozula geçmek şart olur.

Tam tersine, aşırı düşük miktarda plastik basmaya çalışmak da benzer bir soruna yol açabilir. Haznedeki basınç çok düşerse erimiş plastiğin yüzey gerilimi akışı tutar; plastik ara ara büyük bir damla halinde fışkırıp diğer yerleri boş bırakabilir.

Akış yüzdesini doğrudan artırma
----
Yukarıdakilerin hiçbiri sorunu çözmezse geçici bir çare olarak Cura'daki [Akış (Flow)](../material/material_flow.md) ayarını doğrudan yükseltebilirsiniz.

* **Ne zaman işe yarar?** Mekanik veya kalibrasyon kaynaklı bulunamayan ufak eksiklikleri pratik şekilde kapatır.
* **Ne zaman işe yaramaz ve riski nedir?** Nozul tıkalıysa veya akışı fiziksel olarak engelleyen bir durum varsa akışı artırmak bir işe yaramaz. Ayrıca akışı gereğinden fazla yükseltmek, normal basılan bölgelerde fazla plastik birikmesine (overextrusion) neden olabilir.
