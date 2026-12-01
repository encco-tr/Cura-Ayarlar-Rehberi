Düğüm Boyutu (WP Knot Size)
====
[Kafes Baskı Stratejisi](wireframe_strategy.md) "Knot" (Düğüm) olarak seçildiğinde, her testere dişinin tepesinde yapılan yukarı ve geri hareketinin büyüklüğünü belirler.

![Düğümün nasıl çizildiği ve boyutunun neleri etkilediği](../../../articles/images/wireframe_top_jump.svg)

Düğüm hareketi şu 3 adımda gerçekleşir:
1. Nozul önce bu ayarda girilen mesafe kadar yukarı çıkar ve aynı anda bu mesafenin yarısı kadar geriye gider.
2. Eğer [tepe beklemesi](wireframe_top_delay.md) varsa, düğümün en uç noktasında o süre kadar bekler.
3. Sonra normal yüksekliğine geri inerken bu ayardaki değerin 1,5 katı kadar ileri gider ve dikey çizgiden tam bu değer kadar uzağa konumlanır.

* **Ne sağlar?** Üstteki yatay halkanın testere dişine rahatça tutunacağı bir yüzey oluşturur. Sağa sola hafif taşkın yapısı sayesinde halka tam hizada gelmese bile yapışmayı kolaylaştırır, yukarı uzantısı halkayı alttan destekler ve geri çekme yapılmadığı için sızan plastik ekstra bir tutunma damlası bırakır.
