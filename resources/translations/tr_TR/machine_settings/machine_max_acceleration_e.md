Maksimum Filament İvmelenmesi (Maximum Filament Acceleration)
====
Yazıcının filament besleme motorunun (ekstrüder) firmware sınırlarına göre çıkabileceği en yüksek ivmelenme değerini belirtir.

* **Neyi etkiler?** Baskıyı doğrudan değiştirmez; yalnızca Cura'nın **baskı süresini doğru tahmin etmesini** sağlar.
* **Nasıl işler?** Cura'nın verdiği [ivmelenme](../speed/acceleration_print.md) değerinin üst sınırı yoktur; ancak Cura, yazıcı yazılımının her eksene bir sınır koyduğunu varsayar. Besleme motorunun ivmesi bu değeri aşarsa, Cura süre tahminini firmware'in hızı kısıtlayacağını hesaba katarak düzeltir. (Birden fazla eksen aynı anda çapraz hareket ettiğinde toplam ivme daha yüksek olabilir.)
* **Neden önemlidir?** Kullanılan yazılıma göre baskı ivmelenmesi besleme motorunu da etkilediği için bu sınıra sıkça takılınır. Özellikle geri çekme (ipliklenmeyi önleme) sürelerinin doğru hesaplanması için bu ayarın doğru girilmesi önemlidir.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
