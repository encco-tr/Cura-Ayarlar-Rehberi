Çakışan Hacimleri Birleştirme (Union Overlapping Volumes)
====
Tek bir model dosyasının içinde birbiriyle kesişen birden fazla hacim varsa, normalde iki hacmin üst üste bindiği ortak bölge boş kalır. Bu ayar açıldığında Cura içerideki kesişim duvarlarını yok sayar ve tüm parçayı tek parça gibi doldurur.

![Birbiriyle kesişen iki küpten oluşan model](../../../articles/images/meshfix_union_all_shell.png)
![Ayar kapalıyken kesişen bölgenin boş kalması](../../../articles/images/meshfix_union_all_disabled.png)
![Ayar açıldığında ortadaki boşluğun dolması](../../../articles/images/meshfix_union_all_enabled.png)

* **Kapalıysa (Varsayılan davranış):** Cura [Tek-Çift (Even-Odd)](https://en.wikipedia.org/wiki/Even%E2%80%93odd_rule) kuralını uygular; yani bir bölgeyi ancak tek sayıda duvar sınırı çevreliyorsa doldurur. İki hacmin kesiştiği ortak alan çift kat sınır içinde kaldığı için boş bırakılır.
* **Açarsan:** Kural [Sıfır Olmayan (Nonzero)](https://en.wikipedia.org/wiki/Nonzero-rule) yöntemine döner; etrafında kaç kat duvar sınırı olduğuna bakılmaksızın içeride kalan her yer eksiksiz doldurulur ve parça sağlam basılır.

**Dikkat:** Bu ayar yalnızca aynı model dosyasının içindeki hacimlerde işe yarar. Cura'ya ayrı ayrı yüklediğin birden fazla modeli tablada üst üste bindirdiysen bu ayar etki etmez; o durum için "Çakışan Modelleri Çıkarma" (Remove Mesh Intersection) ayarını kullanmalısın.
