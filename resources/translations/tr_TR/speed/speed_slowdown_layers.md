Yavaş Basılacak Katman Sayısı (Number of Slower Layers)
====
İlk katmanı yavaş basmak her zaman yetmez; bu ayar, baskının ilk katman hızından normal baskı hızına kaç katman boyunca kademeli olarak çıkacağını belirler.

![İlk katmandan sonra baskı hızının kademeli olarak 50 mm/s seviyesine çıkışı](../../../articles/images/speed_slowdown_layers.svg)

İlk katmandan başlayarak hız, belirlediğin katman sayısı boyunca adım adım normal hıza yükselir (veya düşer). Dış duvar, üst/alt yüzey ve iç dolgu farklı hızlara sahipse her biri kendi normal hızına ayrı ayrı kademeli olarak geçer.

* **Katman sayısını artırırsan:**
  * İkinci ve üçüncü katmanlar hâlâ tablaya çok yakın olduğu için hızlı hareketlerin baskıyı tabladan söküp atma riskini azaltırsın.
  * İlk katmandaki düşük hız ile normal baskı hızı arasında büyük fark varsa, nozuldaki filament akışının bu farka yetişemeyip eksik plastik basmasını (under-extrusion) önlersin.
  * Tek eksi yanı toplam baskı süresinin uzamasıdır.
* **Katman sayısını azaltırsan:** Baskı daha çabuk normal hıza çıkar ve süre kısalır; ancak ilk birkaç katmanda tabladan kalkma veya ani hız geçişinde eksik akış riski artar.
