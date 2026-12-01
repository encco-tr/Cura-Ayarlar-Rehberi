Minimum Baskı Hızı (Minimum Speed)
====
Yazıcının küçük katmanları soğutmak için yavaşlarken düşebileceği en alt baskı hızını belirler.

[Minimum Katman Süresi](cool_min_layer_time.md) ayarını tutturmak için yazıcı hızını düşürür ki fan plastiği daha uzun süre soğutabilsin. Ancak nozul aşırı yavaşlarsa, sıcak uç alttaki katmanların ve yan duvarların üzerinde fazla oyalanıp ısı yayar; bu da plastiği bozar ve bölgesel sarkmalara yol açar. İşte bu ayar hızın aşırı düşmesini engeller.

![Hangi fan hızının nerede kullanıldığını gösteren grafik](../../../articles/images/cool_fan_speed.svg)

Örneğin normalde 30 mm/s hızla 3 saniyede basılan küçük bir katman için Minimum Katman Süresi 10 saniye ayarlıysa, yazıcının hızı 9 mm/s'ye düşürmesi gerekir. Fakat Minimum Baskı Hızı 10 mm/s ayarlıysa yazıcı katmanı 10 mm/s hızla 9 saniyede bitirir. [Kafayı Kaldırma](cool_lift_head.md) açıksa kalan 1 saniyeyi kafa yukarıda bekler, kapalıysa beklemeden yeni katmana geçer.

**Artırınca veya azaltınca ne değişir?**
* **Artırınca:** Nozul küçük alanlarda aşırı yavaşlayıp plastiği yakmaz/eritmez; ancak katman süresi dolmadığı için Kafayı Kaldırma ayarı devreye daha sık girer.
* **Azaltınca:** Yazıcı daha yavaş basarak süreyi hareket halindeyken doldurmaya çalışır; çok düşük değerlerde sıcak nozul sebebiyle yüzey pürüzlenebilir veya çökebilir.
