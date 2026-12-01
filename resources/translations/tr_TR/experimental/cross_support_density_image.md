Destek İçin Çapraz Yoğunluk Görseli (Cross Fill Density Image for Support)
====
Seçtiğiniz bir görsel dosyasındaki siyah-beyaz tonlara göre destek (support) yapısının farklı bölgelerinde farklı yoğunluklar oluşturmanızı sağlar. Çizgileri bölüp akışı kesmeden ve yapıyı zayıflatmadan yoğunluk değiştirebildiği için bu ayar yalnızca [Cross deseninde](../support/support_pattern.md) çalışır.

![Kenarlarda daha yoğun basılmış destek yapısı](../../../articles/images/cross_support_density_image.png)
![Bu destek yoğunluğunu oluşturmak için kullanılan maske görseli](../../../articles/images/cross_support_density_image_mask.png)

Görselin konumu yerel dosya yolu olarak girilir (örneğin Windows'ta `C:\Projects\3D Printing\support_density.png` veya Unix'te `/home/ghostkeeper/3d_printing/support_density.png`). JPG, PNG, TGA, BMP, PSD, GIF, HDR ve PIC formatları desteklenir. Görsel, baskıdaki tüm sahnenin sınır kutusuna tam oturacak şekilde ölçeklenir:

* Görselin **siyah** olduğu yerlerde ayarlı olan [destek yoğunluğu](../support/support_infill_rate.md) uygulanır.
* Görselin **beyaz** olduğu yerlerde destek yoğunluğu %0'a yaklaşır.
* **Hassasiyet ve sınırlar:** Destek yoğunluğu [destek çizgi mesafesi](../support/support_line_distance.md) ile belirlenen sınırı aşamaz, sadece azaltılabilir. Genel destek yoğunluğu çok düşükse Cura yoğunluğu değiştirecek pek fırsat bulamaz ve görseli kabaca takip eder; yüksek yoğunluklarda ise görsele çok daha sadık kalınır. Yoğunluk yalnızca iki katına çıkarılıp yarıya indirilebildiği için Cura daha yüksek doğruluk elde etmek amacıyla [dither](https://en.wikipedia.org/wiki/Dither) tekniği uygular.
* **Ne işe yarar?** Modelin sarkmaya çok yatkın veya yüksek hassasiyet isteyen kısımlarının altındaki desteği bölgesel olarak sıklaştırabilirsiniz. Böylece tüm baskının süresini uzatmadan ve desteği sökmeyi zorlaştırmadan kritik yerleri daha sağlam desteklemiş olursunuz.

**Bu ayar Cura proje dosyalarıyla başka bilgisayarlara sağlıklı aktarılmaz. Proje dosyası görselin kendisini değil, yalnızca dosya yolunu kaydeder. Projeyi başka bir bilgisayarda açtığınızda yoğunluk görseli büyük ihtimalle yüklenmeyecektir.**
