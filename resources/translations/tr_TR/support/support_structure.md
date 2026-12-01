Destek Yapısı Türü (Support Structure)
====
Bu ayar, havada kalan kısımları tutmak için Cura'nın hangi destek algoritmasını kullanacağını seçmeni sağlar. Seçtiğin yapı; filament tüketimini, baskı süresini ve söküm kolaylığını doğrudan değiştirir.

Normal Destek (Normal)
----
![Normal destek yapısı](../../../articles/images/support_type_everywhere.png)

Klasik yöntemdir; havada kalan bölgenin tam altından dümdüz aşağı, tablaya veya modelin alt kısımlarına kadar inen dikey sütunlar örer.

* **Artıları:** Tablaya ve modele geniş bir alanla tutunduğu için çok sağlamdır. Ayarların tam oturmadığı veya kalibrasyonu zayıf yazıcılarda bile baskıyı kurtarır. Şekli basit olduğu için dilimleme (slice) süresi çok kısadır ve nerelerin destekleneceği net göründüğünden müdahale etmesi kolaydır.
* **Eksileri:** Geniş temas yüzeyi yüzünden baskı bitince sökmesi zor olabilir ve model yüzeyinde iz bırakabilir. Ayrıca çok fazla filament harcar ve baskıyı uzatır; bunu azaltmak için [konik destek](../experimental/conical_overhang_enabled.md) ayarını kullanabilirsin.
* **İpucu:** Geniş alanları düzgün tutmak için uygun bir [iç dolgu deseni](support_pattern.md) seçilir. Kolay sökmek için Zikzak (Zigzag) deseni tercih edilebilir; daha taş gibi bir destek istersen farklı desenlere ekstra [dış duvar](support_wall_count.md) ekleyebilirsin.

Ağaç Destek (Tree)
----
![Ağaç destek yapısı](../../../articles/images/support_structure_tree.png)

Tabladan ince bir gövde olarak başlayıp, modelin etrafından dolanarak sadece ihtiyaç duyulan havada kalan noktalara dallar uzatan organik yapıdır.

* **Artıları:** Normal desteğe göre genellikle %50 ila %75 daha az filament harcar, ciddi zaman ve maliyet tasarrufu sağlar. Modelin etrafından dolaşıp mümkün olduğunca doğrudan tablaya bastığı için modelin üst yüzeylerine zarar vermez. Temas noktaları ufak olduğundan sökmesi çok kolaydır ve daha temiz alt yüzeyler verir.
* **Eksileri:** Dilimleme süresi normal desteğe göre çok daha uzundur, özellikle uzun modellerde sabırlı olmak gerekir. İnce dallar basılırken filament akışı sık sık kesilip yeniden başladığı için PVA veya esnek (TPU) gibi basması zor filamentlerle iyi çalışmaz. Düz ve eğimli mekanik parçalarda bazen yeterli dal atamayabilir.
* **Yapısı:** Ağaç destek varsayılan olarak içi boş basılır ve şeklinden dolayı gayet sağlamdır. Yine de dalların içini doldurup ekstra güçlendirmek istersen standart [destek yoğunluğu](support_infill_rate.md) ayarını artırabilirsin. Dalların ne kadar yatay uzanabileceği ise [Ağaç Destek Dal Açısı](support_tree_angle.md) ile sınırlanır.
