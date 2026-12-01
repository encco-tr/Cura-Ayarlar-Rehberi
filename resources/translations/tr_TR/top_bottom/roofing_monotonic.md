Tek Yönlü En Üst Yüzey Sırası (Monotonic Top Surface Order)
====
Normalde Cura, en üst yüzey çizgilerini nozulun boşta gezmesini en aza indirecek sırayla basar; bu yüzden farklı bölgelerde çizgiler ters yönlerden buluşur. Bu ayarı açtığında yan yana gelen her çizgi hep aynı yönden birbirinin üzerine bindirilerek basılır.

Baskı çizgileri tam dikdörtgen kesitli olmadığı için yanındaki çizgiye hafifçe biner ve ince bir eğim oluşturur. Farklı yönlerden binen çizgiler ışığı farklı yansıttığı için üst yüzeyde parlaklık farkları ve ek izleri görünür. Tek yönlü sıra, bindirmeyi tüm yüzeyde aynı yaparak tek tip, pürüzsüz bir görünüm sağlar.

![Tek yönlü sıra kapalıyken oluşan parlaklık farkları](../../../articles/images/skin_monotonic_disabled.gif)
![Tek yönlü sıra açıkken hep aynı köşeden düzenli ilerleyen baskı](../../../articles/images/skin_monotonic_enabled.gif)

* **Etkisi:** Tamamen görsel bir iyileştirme sağlar, mekanik sağlamlığa bir katkısı yoktur. Boşta gezme (travel) süresini ise ihmal edilecek kadar az artırır.
* **İpucu:** Nozulun taze üst yüzeyi çizmemesi için bu ayarı, [parça içinden gezme (Combing)](../travel/retraction_combing.md) ayarını üst yüzeylerden kaçınacak şekilde seçerek ve gerekirse [Z atlaması (Z Hop)](../travel/retraction_hop.md) açarak birlikte kullanabilirsin. Alternatif olarak [ütüleme (Ironing)](../top_bottom/ironing_enabled.md) açabilirsin; ancak ütüleme bu ayarı tamamen geçersiz kılar ve kendi [tek yönlü ütüleme](../top_bottom/ironing_monotonic.md) seçeneğini kullanır.
