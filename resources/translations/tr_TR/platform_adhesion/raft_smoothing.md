Alt Taban Köşe Yumuşatma (Raft Smoothing)
====
Alt tabanın (Raft) içe bakan keskin köşelerini yuvarlatır ve dar girintileri doldurarak daha tok bir taban oluşturur. Girdiğin değer, köşelere uygulanacak yayın yarıçapıdır; bu yarıçaptan küçük tüm boşluklar kapatılır.

![Yumuşatma yok](../../../articles/images/raft_smoothing_0mm.png)
![5 mm yarıçap ile yumuşatma](../../../articles/images/raft_smoothing_5mm.png)

* **Değeri artırınca:** İnce köprülerle birbirine bağlanan kısımlar alt tabanda daha sağlam birleşir ve tabanın eğilip bükülmesi zorlaşır. Tablaya temas eden yüzey büyüdüğü için tutunma artar; ayrıca dış çevre kısaldığından köşelerden kalkmanın (warping) başlayabileceği noktalar azalır.
* **Dikkat edilmesi gereken:** Alt tabanın toplam hacmi büyüdüğü için daha fazla filament harcanır ve alt taban genelde yavaş basıldığından baskı süresi uzar.
