Yüzey Modu (Surface Mode)
====
Bu ayar, 3D modelinde kapalı bir hacim oluşturmayan (ucu açık kalmış, tek katmanlı) yüzeylerin nasıl basılacağını seçer. Normalde Cura kapalı olmayan çizgileri hatalı sayıp baskıdan atar; bu ayarla istersen sadece ince yüzeyler basabilir ya da sorunlu modellerdeki açık yüzeyleri de baskıya dahil edebilirsin.

Seçeneklere göre baskıda şunlar değişir:
* **Normal:** Sadece kapalı ve içi dolu hacimleri basar; açık kalan tekil yüzeyleri görmezden gelir.
* **Yüzey (Surface):** Modeli kapalı bir hacim gibi değil, baştan sona tek duvar kalınlığında açık yüzeyler olarak basar.
* **İkisi Birden (Both):** Kapalı kısımları normal şekilde (duvarı ve dolgusuyla) basar, açık kalan ekstra yüzeyleri ise yanına tek duvar halinde ekler.

![Normal modda sağdaki tekil açık yüzey baskıdan çıkarılır](../../../articles/images/magic_mesh_surface_mode_normal.png)
![Yüzey modu modeli kapalı hacim saymadan sadece dış yüzeylerini basar](../../../articles/images/magic_mesh_surface_mode_surface.png)
![İkisi Birden modunda hem normal hacim hem de sağdaki açık yüzey birlikte basılır](../../../articles/images/magic_mesh_surface_mode_both.png)

Açık yüzey basarken bilmen gereken kritik noktalar:
* **Tek duvar basar:** Açık yüzeylerin içi-dışı belli olmadığı için üst ve alt yüzey, iç dolgu veya destek (support) üretilmez; sadece dikey yüzeyler tek çizgi halinde basılır.
* **Dış duvar hızı geçerlidir:** Bu yüzeyler dış duvar gibi düşünülür; dış duvar hızı ve çizgi genişliği ayarlarından doğrudan etkilenir.
* **Ölçü kayması yaşanabilir:** Normal hacimlerde dış duvar model sınırının içine doğru basılırken, açık yüzeylerde çizgi tam yüzeyin ortasından geçirilir (yarısı sağa, yarısı sola taşar). Bu yüzden "İkisi Birden" seçeneğiyle eksik bir duvarı tamamlamaya çalışırsan, açık yüzey normal duvarla tam hizalanmaz ve yarım çizgi genişliği kadar dışarı kayar.
