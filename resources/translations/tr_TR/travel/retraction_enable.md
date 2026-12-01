Geri Çekmeyi Etkinleştir (Enable Retraction)
====
Bu ayar, nozul bir noktadan diğerine boşta geçerken filamenti hızla geriye çekerek ucundan plastik sızmasını ve ipliklenmeyi önler. İtme motoru dursa bile nozul içindeki basınçlı erimiş plastik bir süre daha akmaya devam eder; geri çekme işlemi nozul ağzındaki basıncı anında keserek temiz geçişler sağlar.

![Geri çekme kapalıyken parçalar arasında yoğun ipliklenme oluşur](../../../articles/images/retraction_enable_disabled.png)
![Geri çekme açıkken mavi geçiş çizgileri temizlenir](../../../articles/images/retraction_enable_enabled.png)

Geri çekme işlemi, sadece ipliklenme riski yüksek olan görünür geçişlerde uygulanır; iç dolgu içindeki veya destekten desteğe yapılan geçişlerde genelde yapılmaz. Ayrıca filamentin dişlide aşınmaması için sıklığı [En Fazla Geri Çekme Sayısı](retraction_count_max.md) ve [En Az Akış Mesafesi Penceresi](retraction_extrusion_window.md) ayarlarıyla sınırlandırılır.

* **Açınca (Avantajları)**: Parçalar arasında oluşan örümcek ağı gibi ipliklenmeyi ve nozulun dış duvara girdiği yerlerde oluşan plastik topaklarını büyük ölçüde yok eder.
* **Açınca (Dezavantajları)**: Her geri çekme baskıya az da olsa ekstra süre ekler. Akış sık sık kesilip başladığı için ölçü hassasiyetinde, yüzey çizgilerinde veya çizgi başlarında hafif eksik akış sorunları yaşanabilir; aşırı sık yapılırsa filament besleme dişlisinde aşınabilir.

**Esnek filamentlerde (TPU vb.)**: İpi geriye çekmek filamenti nozuldan çıkarmak yerine sadece esnetir. Bu malzemelerde geri çekmeyi açmak genellikle pek işe yaramaz ve baskıyı gereksiz yere uzatır.
