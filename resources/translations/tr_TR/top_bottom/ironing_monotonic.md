Tek Yönlü Ütüleme Sırası (Monotonic Ironing Order)
====
Normalde Cura, ütüleme (Ironing) yaparken nozulun boşta gezeceği mesafeyi en kısa tutacak şekilde çizgi sırasını belirler. Bu ayarı açtığında ise yan yana gelen tüm ütüleme çizgileri hep aynı yönden birbirinin üzerine bindirilerek basılır.

Ütüleme çizgileri nozul çapından çok daha ince olduğu için yanındaki çizgiyle üst üste biner ve hafif bir eğim oluşturur. Çizgiler farklı yönlerden bindirilirse ışığı farklı yansıtır; yüzeyde yer yer parlak, yer yer mat şeritler görünür. Tek yönlü sıra, bu bindirmeyi tüm yüzeyde aynı tutarak ışığın eşit dağılmasını hedefler.

Ancak bu ayar, [üst ve alt yüzeydeki tek yönlü sıralama](skin_monotonic.md) kadar büyük bir fark yaratmaz. Çünkü ütülemede filament akışı o kadar düşüktür ki nozul normal baskıdan ütülemeye geçerken akış farkından dolayı başlangıçta hafif bir kalınlık ve dur-kalk sınır izi bırakır. Tek yönlü sıra bu izleri yok edemez; bu yüzden yazıcında akış kontrolü çok hassas değilse pratikte etkisi sınırlı kalır.

* **Ayar açıkken:** Işık yansıması teorik olarak daha dengeli olur, boşta gezme (travel) süresi ise yok denecek kadar az artar.
* **İpucu:** En temiz üst yüzey için bu ayarı, [parça içinden gezme (Combing)](../travel/retraction_combing.md) ayarını üst yüzeylerden kaçınacak şekilde seçerek ve gerekirse [Z atlaması (Z Hop)](../travel/retraction_hop.md) açarak birlikte kullanabilirsin.
