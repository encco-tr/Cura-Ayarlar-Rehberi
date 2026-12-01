Kapsamlı Yüzey Dikme (Extensive Stitching)
====
Cura'nın bir modelin içini doğru doldurabilmesi için model yüzeyinin her yerden tamamen kapalı (su geçirmez) olması gerekir. Blender veya SketchUp gibi 3D baskıdan ziyade görsel tasarım odaklı programlarda çizilen modellerde bazen açık kenarlar veya iç içe fazladan duvarlar kalır ve bu ayar o boşlukları zorlayarak kapatmaya çalışır.

![X-ray görünümü modelin içinde fazladan bir yüzey kaldığını gösteriyor](../../../articles/images/meshfix_extensive_stitching_xray.png)
![Ayar kapalıyken sadece düzgün kapalı olan kısım basılıyor](../../../articles/images/meshfix_extensive_stitching_disabled.png)
![Ayar açıkken ayrı kalan parça gövdeye düzgünce ekleniyor](../../../articles/images/meshfix_extensive_stitching_enabled.png)

* **Açıksa:** Cura, model yüzeyindeki küçük açıklıkları ve kopuk kenarları daha agresif şekilde birbirine dikip kapatmaya çalışır. Hatalı modellerin eksiksiz basılma şansı artar.
* **Dikkat edilmesi gerekenler:** Dilimleme (slicing) süresi uzar ve nadir de olsa Cura yanlış kenarları birbirine bağlayarak modelin şeklini bozabilir; bu yüzden sadece sorunlu modellerde açmanız önerilir.
