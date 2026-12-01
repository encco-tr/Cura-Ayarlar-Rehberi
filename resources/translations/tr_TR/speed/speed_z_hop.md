Z Zıplatma Hızı (Z Hop Speed)
====
Kafa bir noktadan diğerine geçerken Z ekseninin dikey olarak yukarı kalkıp inme hızını ayarlar. Bu sıradaki yatay hareket hızı ise [Boşta Gezme Hızı](speed_travel.md) ayarından gelir.

![Dikey hareket Z Zıplatma Hızı ile yapılır](../../../articles/images/speed_z_hop.svg)

<!--if cura_version >= 4.2-->Z Zıplatma Hızı, katmanlar arası geçişteki yükselme hareketinde de kullanılır. Ancak pratikte tek bir katman kalınlığı kadar yükselme mesafesi çok kısa olduğu için bu hızın pek bir etkisi olmaz; hareket çoğu zaman maksimum hıza çıkamadan ivmelenme sınırına takılır.<!--endif-->

Çoğu 3D yazıcıda Z ekseni sağlam ama yavaştır. Bu yüzden bu ayarı kendi yazıcının Z ekseni sınırlarına göre düşünmek gerekir:

- **Artırdığında:** Z motorunu sınırlarına zorlarsan motor adım kaçırabilir; bu da zıplama sonrası nozulun yanlış yükseklikte kalmasına neden olur. Öte yandan nozul baskı yüzeyinden daha çabuk uzaklaştığı için yüzeydeki topaklanma/damla izlerini küçültebilir.
- **Azalttığında:** Z motorunun adım kaçırma ihtimali düşer ve katman yüksekliği daha kararlı kalır.
- **Not:** Z ekseni ivmelenme değerleri genelde düşük olduğu için, Z zıplama mesafesi çok yüksek değilse ya da hız çok düşük ayarlanmadıysa yazıcı çoğu zaman burada yazan hıza ulaşamadan hareketi tamamlar.
