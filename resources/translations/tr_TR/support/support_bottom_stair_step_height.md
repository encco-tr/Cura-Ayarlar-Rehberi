Destek Basamak Yüksekliği (Support Stair Step Height)
====
[Destek Yerleşimi](support_type.md) ayarı "Her Yer" (Everywhere) seçiliyken destek modelin üstüne oturursa, Cura desteğin altını modelin eğimine tamamen yapıştırmak yerine merdiven basamağı gibi kademeli çıkar. Bu ayar, o basamakların yüksekliğini belirler.

![Desteğin alt kısmında oluşan basamaklı yapı](../../../articles/images/support_bottom_stair_step_height.png)

- **Yüksekliği azaltırsan:** Desteğin altı daha pürüzsüz olur ve modele daha çok noktadan tutunur. Destek daha sağlam durur ama modelden sökmesi zorlaşır.
- **Yüksekliği artırırsan:** Destek modele daha seyrek noktalardan temas eder; sökmesi kolaylaşır ama basamaklar genişler.
- **Diğer ayarlarla ilişkisi:** Basamak yüksekliği model yüzeyinden itibaren ölçülür; bu yüzden [Destek Alt Mesafesi](support_bottom_distance.md) değerin varsa bu yükseklikten düşülür ve temas yüzeyi artar. Aynı şekilde [Destek Tabanı](support_bottom_enable.md) açıkken de basamak etkisi azalır. Yüzey çok yatıksa ve küçük bir yükseklik bile aşırı geniş basamak çıkaracaksa, genişliği [Destek Basamak Maksimum Genişliği](support_bottom_stair_step_width.md) sınırlar ve kalan kısımda destek modeli takip eder.
