Dar Z Boşluklarında Yüzey Basma (No Skin In Z Gaps)
====
Modelinde üst/alt yüzey kalınlığından daha dar yatay bir yarık veya boşluk varsa, bu ayar o boşluğun hemen altını ve üstünü tam yüzeyle kapatmakla uğraşmaz. Temel amacı dilimleme ve baskı süresini kısaltmaktır.

![Normalde küçük yatay yarığın etrafı yüzeyle kapatılır](../../../articles/images/skin_no_small_gaps_heuristic_disabled.png)
![Bu ayar açıldığında yüzey tam olarak kapatılmaz](../../../articles/images/skin_no_small_gaps_heuristic_enabled.png)

* **Dilimleme ve baskı süresi:** Cura'nın yüzey yerlerini tarama hassasiyetini düşürdüğü için modelin şekline göre dilimleme süresini %5 ila %30 arası hızlandırır. Dar boşluklarda yüzey yerine iç dolgu basıldığı için baskı da biraz kısalır.
* **Modelde böyle dar boşluk yoksa:** Baskı sonucuna hiçbir etkisi olmaz, sadece dilimleme süresini azaltır.
* **Görünüm ve risk:** Modelde dar yatay yarıklar varsa aralardan iç dolgu dışarıya açık kalabilir. Ancak yarık yeterince darsa üstteki duvarlar hafifçe sarkıp boşluğu kapatacağından çoğu zaman dışarıdan fark edilmez.
