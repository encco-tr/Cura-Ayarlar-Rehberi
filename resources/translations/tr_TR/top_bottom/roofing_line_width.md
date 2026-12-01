En Üst Yüzey Çizgi Genişliği (Top Surface Skin Line Width)
====
[En Üst Yüzey Katman Sayısı](../top_bottom/roofing_layer_count.md) ile ayırdığın en tepedeki katmanlara, alttaki yüzey katmanlarından daha farklı bir çizgi genişliği vermeni sağlar.

Altındaki katmanlar iç dolgunun üstünü kapatıp parçaya sağlamlık verirken, en üstteki katman görünümü güzelleştirir. Tüm [üst ve alt yüzey çizgi genişliğini](../resolution/skin_line_width.md) düşürmek baskıyı çok uzatacağı için, sadece en tepedeki katmanı inceltmek zaman kaybını en aza indirir.

* **Değeri düşürürsen:** Çizgiler incelir, üst yüzey daha pürüzsüz görünür; baskı süresi ise yalnızca çok az uzar.
* **Çok fazla düşürürsen:** Akış, nozulun sağlıklı şekilde plastik basabileceği alt sınırın altına iner; filament kesik kesik damlacıklar halinde gelir ve üst yüzeyde çukurlar / eksik akış izleri oluşur.

Bu yöntem [ütüleme (Ironing)](../top_bottom/ironing_enabled.md) ayarına benzer ama farklı çalışır: Ütüleme aynı katmanın üzerinden ekstra bir geçişle çok az ve bilerek hafif fazla plastik basarak yüzeyi sıvar; bu ayar ise ekstra geçiş yapmadan, en üst katmanı baştan ince çizgilerle örer.
