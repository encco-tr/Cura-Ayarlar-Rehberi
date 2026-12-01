İlk Katman İvmesi (Initial Layer Acceleration)
====
Bu ayar, ilk katmanı basarken baskı kafasının (nozulun) yön değiştirirken ne kadar hızlı ivmeleneceğini kontrol eder. Baskının en kritik aşaması olan ilk katman için, modelin geri kalanından farklı bir ivme değeri ayarlayabilirsin.

Normalde dış duvar, iç dolgu, destek veya alt yüzey gibi kısımların ivmeleri ayrı ayrı ayarlanabilir; ancak ilk katmanda bu ayarların hepsi devre dışı kalır ve tek bir değer olarak bu ayar geçerli olur. Yine de ilk katmandaki boşta hareketlerle plastik basma hareketlerini [İlk Katman Boşta Hareket İvmesi](acceleration_travel_layer_0.md) ve [İlk Katman Baskı İvmesi](acceleration_print_layer_0.md) üzerinden ayırabilirsin. [Etek / Tutunma Kenarlığı İvmesi](acceleration_skirt_brim.md) ise etek ve kenarlık için bu ayarı da ezer.

- **Artırırsan:** Baskı kafası daha seri hızlanır, ilk katman biraz daha çabuk biter; ancak sert ivmelenme yazıcıda titreşim yaratır. Bu titreşim özellikle baskı tablasının aşağı yukarı titremesine yol açıp ilk katmanın tablaya tutunmasını bozabilir.
- **Azaltırsan:** Titreşim azalır ve ilk katman tablaya çok daha sağlam yapışır, sadece baskı süresi biraz uzar. Fakat değeri gereğinden fazla düşürürsen köşe dönüşlerinde filament akışı düzensizleşir ve bu da yine tutunma sorununa yol açabilir.
