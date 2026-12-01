Yüzey Kenarı Destek Katmanı (Skin Edge Support Layers)
====
İçbükey veya kademeli modellerde üst yüzeyin bir kenarı iç dolgunun tam ortasında, havada bitebilir. Bu ayar, o kenarın hemen altına iç dolgunun içinden geçen ekstra bir destek çizgisi atarak yüzeyin sarkmasını azaltır.

![Yüzey kenarı alttan iç dolguyla yeterince desteklenmiyor](../../../articles/images/skin_edge_support_thickness_0.png)
![Yüzey kenarının altına iç dolgu içinden bir destek çizgisi çekiliyor](../../../articles/images/skin_edge_support_thickness.png)

Tek bir katmandaki çizgi boşlukta yine sarkabileceği için desteğin alt alta kaç katman boyunca basılacağını buradan seçebilirsin. İstersen aynı ayarı katman sayısı yerine [kalınlık](skin_edge_support_thickness.md) olarak da girebilirsin.

Katman sayısını artırdığında:
* **Görünüm:** Üst yüzey kenarı alttan daha iyi tutulur; bir uçtan diğerine düzgünce köprüleme yapıldığı için üst yüzey daha pürüzsüz çıkar.
* **Süre ve maliyet:** Baskı biraz daha uzun sürer ve biraz daha fazla filament harcanır.

İç dolgu yoğunluğun zaten yüksekse üst yüzeyde pek fark yaratmaz, hatta içeride [aşırı filament akışına](../troubleshooting/overextrusion.md) yol açabilir. Yüksek dolguda `0` katman bırakmak en doğrusudur.
