G-kodu Türü (G-code Flavor)
====
Cura'nın yazıcına göndereceği G-kodu komutlarının hangi yazılım (firmware) dilinde yazılacağını seçer. Yazıcıların çoğu hareket ve ısıtma gibi temel komutları aynı anlasa da, destekledikleri özel komutlar ve başlangıç ayarları kullandıkları yazılıma göre değişir.

Yazıcın için en doğru seçeneği firmware belgelerinden kontrol edebilirsin. Piyasadaki çoğu hobi yazıcı varsayılan **Marlin** seçeneğiyle sorunsuz çalışır. Cura'da seçebileceğin G-kodu türleri ve farkları şunlardır:

Marlin
----
En yaygın 3D yazıcı yazılımı olan standart [Marlin](https://marlinfw.org/) ve ondan türeyen yazılımlar için varsayılan seçenektir.

Marlin (Volumetric)
----
Filament akışını uzunluk (mm) yerine hacim (mm³) cinsinden hesaplayan Marlin çeşididir. Başlıca farkları:
* `G1` komutundaki `E` değeri, itilecek filamentin uzunluğu yerine eritilecek plastiğin milimetreküp cinsinden hacmi olarak yazılır.
* G-kodu başındaki istatistiklerde kullanılan filament miktarı da milimetreküp olarak gösterilir.

RepRap
----
[RepRap projesi](https://reprap.org/wiki/RepRap) tabanlı yazıcılar için hazırlanmış G-kodu türüdür. Standarttan farkları:
* Tek ekstrüder olsa bile ilk katman sıcaklığını ayarlarken mutlaka ekstrüderi belirtir.
* Baskı bittiğinde göreceli filament akışına (relative extrusion) geri döner.
* Baskı ve boşta hareket ivmelenmelerini `M204` komutunun `S` parametresi yerine `P` ve `T` parametreleriyle ayarlar.
* Köşe dönüş sertliğini (Jerk) `M205` yerine `M566` komutuyla değiştirir.

Ultimaker 2
----
Malzeme ayarlarını dilimleyici yerine doğrudan yazıcının kendisinden yöneten Ultimaker 2 ailesi içindir. Farkları:
* G-kodunun içinde nozul, tabla veya baskı haznesi sıcaklığı komutları yer almaz.
* Baskı başladığında ilk nozulun [ilk katman baskı sıcaklığı](../material/material_print_temperature_layer_0.md), tablanın ise [ilk katman tabla sıcaklığı](../material/material_bed_temperature_layer_0.md) değerinde olduğu varsayılır.
* `G1` komutundaki `E` değeri filament uzunluğu yerine hacim (mm³) olarak hesaplanır.
* G-kodu başındaki istatistiklerde kullanılan filament miktarı milimetreküp cinsinden verilir.

Griffin
----
Ultimaker 3 ve sonrası modern Ultimaker yazıcılar içindir. Bu yazıcılar G-kodunun başında özel formatta bilgi satırları ister:
* G-kodunun başında baskı süresi, iş adı, başlangıç sıcaklığı ve baskı sınır kutusu gibi bilgileri içeren geniş bir üst bilgi bölümü bulunur.
* G-kodunda baskı haznesi sıcaklığı komutu yer almaz.
* Baskı başında ilk nozulun [ilk katman baskı sıcaklığı](../material/material_print_temperature_layer_0.md) ve tablanın [ilk katman tabla sıcaklığı](../material/material_bed_temperature_layer_0.md) değerinde olduğu varsayılır.
* Yazıcının ilk ekstrüderle başlayacağı varsayılmaz; baskı başında `T` komutuyla başlangıç ekstrüderine geçiş yapılır.
* Her ekstrüder ilk kez baskıya başlarken geri çekme yapmak yerine `G280` komutuyla nozulu akışa başlatan bir ilk topak basar.

Makerbot
----
Eski Makerbot türevi yazıcılarda kullanılan [Sailfish](https://www.sailfishfirmware.com/) tabanlı yazılımlar içindir. Başlıca farkları:
* Sıcaklık değiştirirken `M109` (ısıt ve bekle) yerine beklemeyen `M104` komutunu yazar, ardından sıcaklığa ulaşılana kadar beklemek için `M116` gönderir.
* Diğer türlerde yazılım yuvarlama hatası yapmasın diye her 10 metrede bir `G92 E0` ile `E` değeri sıfırlanırken, bu türde baskı boyunca sıfırlanmaz.
* Ekstrüder değişimi `T` komutları yerine `M135` ile yapılır.
* Fan hızı kademeli verilmez; Cura yüzde 50 ve üzeri fan hızı istediğinde fanı tam açar, altında ise tamamen kapatır.

Bits from Bytes
----
Kendi özel yazılımına sahip Bits from Bytes yazıcılar içindir ve diğer türlerden oldukça farklıdır:
* Filament akış miktarı `E` parametresi yerine besleme motorunun devir sayısı (RPM) ile yazılır.
* Geri çekme (ipliklenmeyi önleme) komutları aktif ekstrüdere göre `M101` veya `M201` ile, geri çekme hızı ise ayrı bir `M108` komutuyla verilir.
* Boşta gezme hareketleri `G0` yerine `M103` komutuyla belirtilir (`G0` hiç yazılmaz).
* Yazıcı `M227` komutuyla otomatik geri çekme moduna alınır.
* Satır sonları yalnızca yeni satır karakteri yerine Windows tarzı satır başı + yeni satır olarak yazılır.
* `G1` komutundaki `E` değeri her 10 metrede bir `G92 E0` ile sıfırlanmaz.

Mach3
----
CNC frezelerin beklediği G-kodu yapısına yakın bir türdür. Tek belirgin farkı vardır:
* Filament akış miktarı `G1` komutunda `E` parametresi yerine `A` parametresiyle yazılır.

Repetier
----
Repetier yazıcılar için hazırlanmıştır ve Repetier dilimleyicisinin çıktısını taklit eder. Farkları:
* Yazılım tabanlı geri çekme açıksa, ekstrüder değişimi sırasındaki geri çekmelerde `G10 S1` komutu gönderilir.
* İvmelenme ayarları `M204` yerine `M201` (baskı ivmesi) ve `M202` (boşta hareket ivmesi) komutlarıyla yapılır.
* Köşe dönüş sertliği (Jerk) `M205` yerine `M207` komutuyla değiştirilir.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez. Tercihler penceresindeki ekli yazıcılar listesinden "Yazıcı Ayarları" ekranını açarak bu ayarı seçebilirsin.**
