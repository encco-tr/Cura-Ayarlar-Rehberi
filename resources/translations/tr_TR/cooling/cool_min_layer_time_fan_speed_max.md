Normal/Maksimum Fan Hızı Eşiği (Regular/Maximum Fan Speed Threshold)
====
Katman süresi kaç saniyenin altına düştüğünde soğutma fanının normal hızdan maksimum hıza doğru yükselmeye başlayacağını belirler.

Bu süreden uzun süren katmanlarda fan [Normal Fan Hızı](cool_fan_speed_min.md) ayarında döner. Katman bu sürenin altına düştüğü anda fan hızı kademeli olarak artmaya başlar ve [Minimum Katman Süresi](cool_min_layer_time.md) sınırına gelindiğinde [Maksimum Fan Hızı](cool_fan_speed_max.md) seviyesine ulaşır.

![Hangi fan hızının nerede kullanıldığını gösteren grafik](../../../articles/images/cool_fan_speed.svg)

**Artırınca veya azaltınca ne değişir?**
* **Artırınca:** Küçük olmayan orta boy katmanlarda bile fan daha erken hızlanmaya başlar ve soğutma artar.
* **Azaltınca:** Fan daha uzun süre normal hızında kalır; yalnızca gerçekten çok kısa süren küçük katmanlarda hızlanır.
* **Önemli ipucu:** Bu değeri Minimum Katman Süresi ile aynı yapmaktan kaçın ve arada mutlaka birkaç saniye fark bırak. İki değer aynı olursa, eşik altında fan aniden tam güce çıkıp keskin bir geçiş yapar ve parçanın dış yüzeyinde yatay bir şerit (renk/parlaklık farkı) izi bırakır. Arada pay bırakmak geçişi yumuşatır ve izi önler.
