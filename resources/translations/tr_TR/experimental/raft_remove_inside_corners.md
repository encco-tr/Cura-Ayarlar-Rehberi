Alt Taban İç Köşelerini Kaldır (Remove Raft Inside Corners)
====
Alt tabanın (Raft) tüm içe dönük girintilerini doldurup onu tamamen [dışbükey bir şekle](https://en.wikipedia.org/wiki/Convex_set) dönüştürür. Yani alt taban artık modelin girinti çıkıntılarını birebir takip etmez, sadece dış köşelerden oluşur.

![Alt taban artık modelin şeklini takip etmez](../../../articles/images/raft_remove_inside_corners.png)

Bu ayar pratikte [yumuşatma](../platform_adhesion/raft_smoothing.md) değerini çok yüksek tutmakla aynı sonucu verir:

* **Açarsanız (Sağlamlık ve tutunma):** Modelden dışarı doğru uzanan ince ve küçük alt taban çıkıntıları ortadan kalkar. Özellikle kalkmaya meyilli malzemelerde bu küçük uçlar tabladan kolayca ayrılır; iç köşeleri kaldırmak bu riski azaltıp baskıyı daha güvenli hale getirir. Taban alanı büyüdüğü için tablaya tutunma gücü de artar.
* **Dezavantajı:** Alt taban büyüdüğü için baskı süresi uzar ve daha fazla filament harcanır.
