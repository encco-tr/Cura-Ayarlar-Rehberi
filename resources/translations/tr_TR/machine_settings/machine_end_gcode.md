Bitiş G-kodu (End G-code)
====
Her baskı bittiğinde yazıcının otomatik olarak çalıştıracağı son komutları buradan belirlersin. Baskı tamamlandıktan sonra nozulu ve tablayı soğutmak, kafayı kenara çekmek ve fanları kapatmak gibi toparlama işleri bu kodlarla yapılır.

Bitiş G-kodunda genelde şunlar yer alır:

* Filamenti biraz geri çekerek nozuldan akmasını önlemek.
* Nozul ısıtıcısını kapatıp soğutmaya almak.
* Baskı tablasının ısıtıcısını kapatmak.
* Fanları durdurmak.

Burada kullanabileceğin komutların kapsamlı bir listesi için [RepRap Wiki](https://reprap.org/wiki/G-code) sayfasına göz atabilirsin.

Ayarlara Referans Verme
----
Bitiş G-kodunu düzenlerken Cura'daki diğer ayarların değerlerini doğrudan kodun içine çekebilirsin. Bunun için Cura'nın arka planda kullandığı ayar anahtarlarını (*key*) yazman gerekir; bu isimler normal arayüzde görünmez. Tüm anahtarların tam listesini Cura kaynak kodundaki [bu belgede](https://github.com/Ultimaker/Cura/blob/master/resources/definitions/fdmprinter.def.json) bulabilirsin.

* Genel bir ayar değerini almak için anahtarı süslü parantez içine yaz: `{setting_key}`
* Birden fazla ekstrüderi olan yazıcılarda belirli bir ekstrüdere ait ayarı çekmek için sonuna numarasını ekle: `{setting_key, #}` (`#` yerine `0`dan başlayarak ekstrüder numarasını yaz).
* Genel ayarlara ekstrüder numarası versen de hepsi için aynı değer gelir; ancak ekstrüdere özel bir sıcaklığı numara vermeden çağırırsan devre dışı olmayan ilk ekstrüderin değeri alınır.

Bu yapıyı kullanarak baskı sonunda nozulu bekleme sıcaklığına düşürebilir veya yazıcının varsayılan ivme ve köşe dönüş sertliği (Jerk) değerlerini geri yükleyebilirsin:

`M104 T0 S{material_standby_temperature, 0} ;bir sonraki baskı için bekleme sıcaklığı`

`M104 T1 S{material_standby_temperature, 1}`

`M204 P{machine_acceleration} T{machine_acceleration}`

Hız değerlerine dikkat et: G-kodu normalde ilerleme hızını milimetre/dakika olarak isterken Cura'daki hız ayarları milimetre/saniye cinsindendir. Bu referansların içinde matematiksel hesaplama yapılamadığı için hız birimini otomatik dönüştürmenin bir yolu yoktur.

Diğer Bilgiler
----
Aynı süslü parantez yöntemini kullanarak dilimleme sırasındaki bazı ekstra bilgileri de koda ekleyebilirsin:

* `{time}`: Dosyanın dilimlendiği yerel saat.
* `{date}`: Dilimleme tarihi.
* `{day}`: Dilimlemenin yapıldığı haftanın günü.
* `{initial_extruder_nr}`: Baskıya başlayacak olan ilk ekstrüderin numarası.
<!--if cura_version>=4.12-->
* `{material_id}`: Aktif filamentin benzersiz kimliği (ekstrüder numarası diğer ayarlar gibi belirtilebilir).
* `{material_name}`: Aktif filamentin adı (genelde satın aldığın sitede yazan ürün adı).
* `{material_type}`: Aktif filamentin türü (PLA, ABS gibi).
* `{material_brand}`: Aktif filamentin üretici markası.
<!--endif-->

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez. Değiştirmek için Tercihler ekranındaki yazıcılar listesine girip "Makine Ayarları" (Machine Settings) butonuna tıklaman gerekir.**
