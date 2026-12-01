Başlangıç G-Kodu (Start G-code)
====
Her baskının en başında yazıcıyı çalışmaya hazır hale getirmek için otomatik çalıştırılan G-code komutlarını buraya yazarsın.

Başlangıç G-kodunda en sık yapılan işlemler şunlardır:
* Nozul ucunu temizleyip plastik akışını başlatma (kenara hazırlık çizgisi çekme)
* Baskı tablasını ısıtma
* Nozulu veya nozulları ısıtma
* Doğru ekstrüderin (filament besleyicinin) seçili olmasını sağlama
* Fanları, ivmelenme (acceleration) veya köşe dönüş sertliği (Jerk) değerlerini ayarlama
* Otomatik tabla seviyeleme (ABL) alma
* Linear Advance ayarını aktif etme

Burada kullanabileceğin komutların kapsamlı listesi için [RepRap Wiki sayfasına](https://reprap.org/wiki/G-code) göz atabilirsin.

Ayarlara atıf yapma
----
Başlangıç G-kodunu düzenlerken Cura'daki diğer ayarların değerlerini kodun içine çekebilirsin. Bunun için ayarların arayüzde görünmeyen iç anahtar adları (*key*) kullanılır. Tüm anahtarların listesine Cura kaynak kodundaki [bu belgeden](https://github.com/Ultimaker/Cura/blob/master/resources/definitions/fdmprinter.def.json) ulaşabilirsin.

Genel (global) bir ayarın değerini almak için anahtar adını süslü parantez içine yazman yeterlidir:

`{setting_key}`

Birçok ayar her ekstrüder için farklı olabilir. Ekstrüdere özel bir değeri çekmek için yanına numarasını eklemelisin (numaralandırma 0'dan başlar):

`{setting_key, #}`

Genel ayarlar da ekstrüder numarasıyla çağrılabilir ama hepsi için aynı değeri döndürür. Ekstrüdere özel bir sıcaklık değerini numara belirtmeden yazarsan, Cura devre dışı olmayan ilk ekstrüderin değerini alır.

Örneğin ön ısıtma veya ivmelenme ayarlarını dinamik yapmak için şu şekilde kullanabilirsin:

`M104 S{material_print_temperature_layer_0, 0} ;pre-heat`

`M140 S{material_bed_temperature_layer_0} ;heat bed`

`M204 P{acceleration_print, 0} T{acceleration_travel, 0}`

`M205 X{jerk_print, 0}`

Hız değerlerine dikkat et: G-code komutları genelde hızı milimetre/dakika (`mm/min`) cinsinden ister, Cura ayarları ise milimetre/saniye (`mm/s`) cinsindendir. Bu süslü parantezlerin içinde çarpma veya bölme hesabı yapılamadığı için hız referanslarını doğrudan kullanamazsın.

Diğer bilgiler
----
Aynı yazım şekliyle dilimlemeye ait yardımcı bilgileri de G-koduna ekleyebilirsin:

* `{time}`: Dilimlemenin yapıldığı yerel saat.
* `{date}`: Dilimlemenin yapıldığı tarih.
* `{day}`: Dilimlemenin yapıldığı haftanın günü.
* `{initial_extruder_nr}`: Baskıya başlayacak ilk ekstrüderin numarası.
<!--if cura_version>=4.12-->
* `{material_id}`: Aktif malzemenin benzersiz kimliği (diğer ayarlar gibi ekstrüder numarası belirtilebilir).
* `{material_name}`: Aktif malzemenin adı (genelde satış sitelerinde gördüğün ürün adı).
* `{material_type}`: Aktif malzemenin türü (PLA, ABS vb.).
* `{material_brand}`: Aktif malzemenin üreticisi.
* `{print_time}`: Tahmini baskı süresi (ISO-8601 formatında).
* `{filament_amount}`: Her ekstrüder için kullanılacak filament uzunluğu (metre cinsinden, köşeli parantezli liste halinde).
* `{filament_weight}`: Her ekstrüder için kullanılacak filament ağırlığı (gram cinsinden, köşeli parantezli liste halinde; makara ağırlığı bilinmiyorsa 0 döner).
* `{filament_cost}`: Her ekstrüder için kullanılacak filamentin maliyeti (tercihlerdeki malzeme sayfasında seçili para biriminde; bilinmiyorsa 0 döner).
<!--endif-->

Başlangıç G-kodundan önce ısıtma
----
Cura, senin başlangıç G-kodun çalışmadan önce gerekli ısıtma komutlarını otomatik olarak ekler; böylece her seferinde nozul ve tabla ısıtma satırlarını kendin yazmak zorunda kalmazsın. Ancak başlangıç G-kodunun içinde nozul veya tabla sıcaklığına atıf yapan bir `{...}` ifadesi kullanırsan, Cura ilgili donanım için otomatik ısıtmayı iptal eder ve kontrolü sana bırakır.

**Bu ayar bir makine ayarı olduğu için normal ayar listesinde görünmez. Tercihler ekranındaki yazıcı listesinden "Machine Settings" (Makine Ayarları) butonuna tıklayarak değiştirebilirsin.**
