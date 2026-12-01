Köprüleme Ayarlarını Aç (Enable Bridge Settings)
====
Modelinde iki ucu destekli, ortası havada kalan (boşluktan atlama / köprüleme gerektiren) bir bölüm varsa, bu ayar o bölgenin hızını, akışını ve fanını ayrı ayrı kontrol etmeni sağlar. Kısacası köprülerin sarkmasını önleyip alt yüzeyini çok daha temiz basmak için ince ayar kapısını açar.

![Köprü tespit edildiğinde alt yüzey çizgileri boşluğu en kısa yoldan geçecek şekilde yönlendirilir](../../../articles/images/bridge_settings_enabled_default.png)
![Köprüleme ayarları açıldığında boşluktan atlayan çizgiler özel ayarlarla basılır](../../../articles/images/bridge_settings_enabled_enabled.png)

Normalde Cura bu ayarı açmasan da boşluktan atlanan yerleri algılar ve [üst ve alt yüzey çizgi yönünü](../top_bottom/skin_angles.md) otomatik olarak en kısa köprüyü kuracak şekilde çevirir. Ama bu ayarı açtığında kontrol tamamen sana geçer.

**Bu ayarı açtığında neleri değiştirebilirsin?**
* **Hız, akış, yoğunluk ve fan:** Köprü atan alt yüzey ve duvar sıraları için baskı hızını, filament akışını, çizgi sıklığını ve fan hızını ayrı ayrı ayarlayabilirsin.
* **Duvar bitişi:** Dış duvarlarda çizgi bitmeden akışı erken kesme (Coasting) ayarını köprülere özel düzenleyebilirsin.
* **Çoklu katman desteği:** [Köprü Çok Katmanlı Olsun (Bridge Has Multiple Layers)](bridge_enable_more_layers.md) açıksa, köprünün üstüne binen 2. ve 3. katmanlara da ayrı hız ve yoğunluk verebilirsin.
* **Algılama sınırı:** [Bir alanın ne kadarının boşlukta kaldığında](bridge_skin_support_threshold.md) köprü sayılacağını ve duvarlar için [en az köprü genişliğini](bridge_wall_min_length.md) ince ayarlayabilirsin.
* **Görünüm ve ölçü doğruluğu:** Kendi yazıcına göre iyi kalibre edersen sarkmalar ciddi oranda azalır, dikey ölçüler daha tutarlı çıkar.
* **Risk:** Yazıcına ve filamentine uygun ayarlamazsan, varsayılan köprülemeden daha kötü bir baskı alma ihtimalin de vardır.
