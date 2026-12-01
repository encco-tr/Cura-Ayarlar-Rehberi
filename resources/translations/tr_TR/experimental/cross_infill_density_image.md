Çapraz İç Dolgu Yoğunluğu Görseli (Cross Infill Density Image)
====
Seçtiğiniz bir görsel dosyasındaki siyah-beyaz tonlara göre parçanın farklı noktalarında farklı iç dolgu yoğunluğu oluşturmanızı sağlar. Çizgileri bölüp filament akışını kesintiye uğratmadan ve dayanımı düşürmeden yoğunluk değiştirebildiği için bu özellik yalnızca [Cross (3D) deseninde](../infill/infill_pattern.md) çalışır.

![Parça içinde bölgelere göre değişen iç dolgu yoğunluğu](../../../articles/images/cross_infill_density_image.png)
![Bu yoğunluk dağılımını oluşturmak için kullanılan maske görseli](../../../articles/images/cross_infill_density_image_mask.png)

Görselin konumu yerel dosya yolu olarak girilir (örneğin Windows'ta `C:\Projects\3D Printing\infill_density.png` veya Unix'te `/home/ghostkeeper/3d_printing/infill_density.png`). JPG, PNG, TGA, BMP, PSD, GIF, HDR ve PIC formatları desteklenir. Görsel, modelin sınır kutusuna tam oturacak şekilde ölçeklenir:

* Görselin **siyah** olduğu yerlerde ayarlı olan [iç dolgu yoğunluğu](../infill/infill_sparse_density.md) uygulanır.
* Görselin **beyaz** olduğu yerlerde iç dolgu yoğunluğu %0'a yaklaşır.
* **Hassasiyet ve sınırlar:** İç dolgu yoğunluğu [iç dolgu çizgi mesafesi](../infill/infill_line_distance.md) ile belirlenen üst sınırı aşamaz, sadece azaltılabilir. Genel yoğunluk çok düşükse Cura yoğunluğu değiştirecek pek alan bulamaz ve görseli yalnızca kabaca takip eder; yüksek yoğunluklarda ise görsele çok daha sadık kalınır. Yoğunluk yalnızca iki katına çıkarılıp yarıya indirilebildiği için Cura daha iyi sonuç almak amacıyla [dither](https://en.wikipedia.org/wiki/Dither) tekniği uygular.
* **Kullanım alanı:** Cross iç dolgu desenleri en çok esnek filamentlerde kullanıldığı için, parçanın belirli yerlerini daha yumuşak veya daha sert yapmak istediğinizde harika sonuç verir (örneğin ayağa göre özel yumuşaklığa sahip ayakkabı tabanı ya da belirli noktalarından bükülen mekanik parçalar).

**Bu ayar Cura proje dosyalarıyla başka bilgisayarlara sağlıklı aktarılmaz. Proje dosyası görselin kendisini değil, yalnızca dosya yolunu kaydeder. Projeyi başka bir bilgisayarda açtığınızda yoğunluk görseli büyük ihtimalle yüklenmeyecektir.**
