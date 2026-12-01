Maksimum Kule Destek Çapı (Maximum Tower-Supported Diameter)
====
Bu ayar, havada kalan bir çıkıntının normal destekle mi yoksa daha sağlam bir [destek kulesi](support_use_towers.md) ile mi tutulacağını belirleyen çap eşiğidir.

![Kılıcın ucu eşik çaptan küçük olduğu için kule ile destekleniyor](../../../articles/images/support_use_towers.svg)

Havada kalan alan bu ayarda girdiğin değerden küçükse Cura devrilmeyen sağlam bir kule oluşturur; büyükse standart destek yapısına geçer.

* **Artırırsan:** Daha geniş alanlar için bile kule üretilmeye başlanır. İnce desteklerin devrilme riski azaldığı için baskı daha garanti olur, fakat biraz daha fazla filament ve zaman harcanır.
* **Azaltırsan:** Yalnızca en minik uçlar kule ile desteklenir, diğer bölgelerde klasik destek kullanılır.
