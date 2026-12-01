Temizleme Kulesini Aç (Enable Prime Tower)
====
Çift veya çoklu ekstruder (nozul) baskılarında, nozul değişimi sonrası akışı hazırlamak için tablanın bir kenarına atık bir kule basar. Beklemede kalan nozuldan sızan plastiği temizlemek ve nozul içi basıncını toparlamak için kullanılan bu kule, baskı bitince çöpe atılır.

![Temizleme kulesinin görünümü ve ölçüleri](../../../articles/images/prime_tower.svg)

Bu ayar açıkken kulenin çalışma mantığı ve baskıya etkileri şunlardır:

- **Dış duvar ve kule sağlamlığı:** Kulenin en dış duvarı her katmanda tek bir ekstruder ile basılır. Cura burada katmanları birbirine en iyi tutunan malzemeyi ([Katman Yapışma Eğilimi](../material/material_adhesion_tendency.md) en yüksek olanı) seçer ki kule baskı sırasında kırılıp devrilmesin. Aynı tip filamentle iki renkli baskı alıyorsan ilk sıradaki ekstruder seçilir.
- **İç kısım ve nozul sıyırma:** Diğer ekstruderler sıra kendilerine geldiğinde bu dış duvarın içine halka şeklinde filament basarak akışı düzene sokar ve bekleme sırasında ucunda biriken sızıntıyı kulenin içine sıyırır. Böylece bu fazlalık parçanın yüzeyine bulaşmaz (bu yüzden kuleye sıyırma kulesi de denir).
- **Gereksiz basım yapmaz:** Katman başında zaten o an aktif olan ekstruder ile devam ediliyorsa, beklemede kalmadığı için o ekstruderin kuleye uğramasına gerek kalmaz.
- **Götürüsü (Dezavantajları):** Baskı süresini uzatır, ekstra filament harcar ve tablada yer kaplar. Ayrıca kulenin dış duvarını tek malzeme ile basmak bazen fazladan ekstruder geçişi gerektirebilir.
