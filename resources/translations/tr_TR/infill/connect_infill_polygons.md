İç Dolgu Halkalarını Birleştir (Connect Infill Polygons)
====
İç dolgu birbirine komşu kapalı halkalardan oluşuyorsa, bu ayar halkaların temas ettiği yerlere küçük bağlantılar atarak hepsini tek bir kesintisiz çizgiye dönüştürür.

Bu ayar yalnızca iç dolgu yan yana kapalı halkalardan oluştuğunda görünür; yani şu şartlardan biri sağlandığında açılabilir:
* [İç dolgu deseni](infill_pattern.md) "Cross" veya "Cross 3D" seçiliyse,
* İç dolgu çizgi sayısı [çift sayı katına çıkarılmışsa](infill_multiplier.md),
* İç dolgunun etrafında en az 2 [ekstra duvar](infill_wall_line_count.md) varsa.

![Çoğaltılmış iç dolgu çizgileriyle oluşan çok sayıda ayrı halka](../../../articles/images/connect_infill_polygons_disabled.png)
![Ayar açıldığında halkalar birbirine bağlanarak tek parça olur](../../../articles/images/connect_infill_polygons_enabled.png)

* **Açınca ne değişir?** Birbirine bağlı her iç dolgu bölgesi tek bir sürekli çizgi olarak basıldığı için aradaki boşta gezme (travel) ve geri çekme hareketleri ortadan kalkar. Özellikle geri çekmesi zor olan ve kesintisiz akış isteyen esnek (TPU gibi) filamentlerde baskıyı çok rahatlatır.
* **Sağlamlık etkisi:** Halkalar içeriden birbirine bağlandığı için iç dolgu sağlamlaşabilir; ancak kafa bağlantı noktalarından hemen önce 180 derecelik keskin dönüşler yapmak zorunda kalır. Bu keskin dönüşler yüzünden bazı model geometrilerinde birleşim yerleri tam kaynamayabilir ve iç dolgu aksine zayıflayabilir.
