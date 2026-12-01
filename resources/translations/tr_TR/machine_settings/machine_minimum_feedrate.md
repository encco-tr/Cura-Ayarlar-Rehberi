Minimum Hareket Hızı (Minimum Feedrate)
====
Çoğu 3D yazıcının temelini oluşturan Marlin yazılımında tüm hareketler için sıfır olmayan bir taban hız bulunur. Bu ayar, yazıcı yazılımındaki o en düşük hız değerini Cura'ya bildirir.

* **Neden sıfır değil?** Motorlara adım sinyali gönderen yazılımın sıfıra bölme hatasına düşmemesi gerekir; hız 0 olursa adımlar arası bekleme süresi sonsuza gider. Bu kural sadece hiçbir motorun dönmediği anlarda devreye girer (örneğin X hareket ederken Y motoru dursa bile sorun olmaz).
* **Süre tahmini:** Cura, baskı başında veya duraklama sonrasında hızlanırken ve baskı sonunda ya da duraklama öncesinde yavaşlayıp dururken süreyi doğru hesaplamak için bu taban hızı dikkate alır.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
