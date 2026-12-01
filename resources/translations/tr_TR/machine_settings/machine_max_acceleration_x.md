Maksimum X Ekseni İvmelenmesi (Maximum Acceleration X)
====
Yazıcının X eksenindeki motor ve mekanik aksamının firmware sınırlarına göre çıkabileceği en yüksek ivmelenme değerini belirtir.

* **Neyi etkiler?** Baskı sonucunu doğrudan değiştirmez; yalnızca Cura'nın **baskı süresini doğru tahmin etmesini** sağlar.
* **Nasıl işler?** Cura'da ayarlanan [ivmelenme](../speed/acceleration_print.md) değerinin bir üst sınırı yoktur; ancak Cura, yazıcı yazılımının eksen bazında sınır koyduğunu varsayar. X eksenindeki ivme bu değeri geçerse, Cura o hareketlerin süresini firmware'in kısıtlama yapacağını hesaba katarak düzeltir. Birden fazla eksen aynı anda çapraz hareket ettiğinde toplam ivme yine de daha yüksek çıkabilir.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
