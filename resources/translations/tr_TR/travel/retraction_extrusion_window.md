En Az Akış Mesafesi Penceresi (Minimum Extrusion Distance Window)
====
Bu ayar, belirli sayıdaki geri çekmenin ne kadarlık bir filament uzunluğu içinde sayılabileceğini belirler. Besleme dişlisinin aynı noktadaki filamenti sürekli ileri geri çekiştirip ezmesini engellemek için [En Fazla Geri Çekme Sayısı](retraction_count_max.md) ayarıyla birlikte çalışır.

![Geri çekme sayısının sınırlandığı kayan filament uzunluğu penceresi](../../../articles/images/retraction_count_max.svg)

Bu mesafe kayan bir pencere gibi işler: Örneğin pencere uzunluğu 3 mm ve en fazla geri çekme sayısı 10 ise, 10. geri çekmeden bu yana filament üzerinde en az 3 mm ilerlenmeden yeni bir geri çekmeye izin verilmez.

* **Pencere uzunluğunu artırınca**: Belirli bir uzunlukta izin verilen geri çekme sıklığı düşer. Filament dişlide ezilmeyeceği için baskı çok daha güvenli ilerler (özellikle yumuşak ve kolay aşınan filamentlerde büyük avantaj sağlar); ancak sınır dolduğunda geri çekme atlanacağı için ipliklenme ve yüzeydeki noktasal kabarcıklar artabilir.
* **Pencere uzunluğunu azaltınca**: Daha sık geri çekme yapılmasına izin verilir; ipliklenme azalır ama küçük ve detaylı yerlerde filamentin dişli tarafından yenme riski yükselir.
