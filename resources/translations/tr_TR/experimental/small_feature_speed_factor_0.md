İlk Katman Küçük Detay Hızı (Small Feature Initial Layer Speed)
====
[Küçük Detay Maksimum Uzunluğu](small_feature_max_length.md) değerinden kısa olan küçük detayların, yalnızca ilk katmanda [normal duvar hızına](../speed/speed_wall.md) göre hangi oranda yavaşlatılacağını ayarlar. Üstteki [diğer katmanların hızından](small_feature_speed_factor.md) bağımsız olarak ayarlanabilir.

* **Neden ilk katmanda daha önemlidir?** İlk katmandaki küçük dairelerin ve delik duvarlarının tablaya değen yüzeyi çok küçüktür. Özellikle [dolgudan önce duvarları basarken](../infill/infill_before_walls.md) bu minik halkalar tablada tek başına kalır ve nozul daha sonra üzerinden geçerken onları söküp koparabilir.
* **Azaltırsanız:** Plastik tablaya daha rahat yayılıp sıkıca tutunur, ilk katmandan parça kopma riski düşer. Yalnızca ilk katmandaki küçük hatları etkilediği için toplam baskı süresine neredeyse hiç etkisi olmaz.
* **Artırırsanız:** İlk katman biraz daha hızlı atılır ama küçük delik ve detayların tabladan kalkma riski büyür.
