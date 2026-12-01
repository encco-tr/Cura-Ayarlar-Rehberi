Aktif Ekstrüderi Her Zaman Yaz (Always Write Active Tool)
====
Bu ayar, G-code içinde ekstrüder (takım) parametresi içeren ısıtma komutlarının yazıcı tarafından nasıl yorumlanacağını belirler. Özellikle çift veya çoklu ekstrüderli yazıcılarda nozul ısıtma komutları olan `M104` ve `M109` için geçerlidir.

Örneğin birinci ekstrüder (`T0`) aktif olarak baskı yaparken şu ısıtma komutu çalıştırıldığında iki farklı davranış görülür:

`M104 S210 T1`

* **Marlin, RepRap, Sailfish ve türevleri:** `T0` ile basmaya devam ederken arka planda ikinci ekstrüderi (`T1`) 210°C'ye ısıtmaya başlar.
* **Smoothieware ve türevleri:** Önce ikinci ekstrüdere (`T1`) geçiş yapar, ardından onu 210°C'ye ısıtır.

Cura ikinci senaryoda nozulun değişmesini istemez. Yazıcınız komutu Smoothieware gibi yorumluyorsa Cura bu ayarı kullanarak G-code'u şu şekilde yazar:

`M104 S210 T1`

`T0`

Yani komut yüzünden yazıcının `T1`'e geçeceğini bildiği için hemen altına `T0` ekleyerek baskı kafasını tekrar aktif nozula geri döndürür.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
