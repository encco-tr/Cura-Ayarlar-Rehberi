Alt Taban İlk Katman Çizgi Aralığı (Raft Base Line Spacing)
====
Alt tabanın (Raft) en alt katmanındaki çizgilerin birbirine ne kadar yakın veya aralıklı basılacağını ayarlar. Mantık olarak [İç Dolgu Çizgi Mesafesi](../infill/infill_line_distance.md) ayarına benzer; asıl amacı alt tabanın tablaya tutunma gücünü belirlemektir.

![Alt taban (Raft) çizgi ölçülerini gösteren şema](../../../articles/images/raft_dimensions.svg)

* **Aralığı azaltırsanız (çizgileri sıklaştırırsanız):**
  * Tablaya değen plastik yüzeyi arttığı için tutunma belirgin şekilde güçlenir.
  * Alt taban biraz daha tok ve esnemez hale gelir.
  * Bu katman çok yavaş basıldığı için aralığı daraltmak baskı süresini diğer alt taban katmanlarına göre daha fazla uzatır.
* **Aralığı artırırsanız:** İlk katman daha hızlı ve daha az filamentle biter, ancak tablaya tutunma alanı azaldığı için kalkma riski artar.
