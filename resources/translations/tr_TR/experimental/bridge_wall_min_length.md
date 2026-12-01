En Kısa Köprü Duvar Uzunluğu (Minimum Bridge Wall Length)
====
Bir duvar sırasının boşluktan atlama (köprüleme) sayılıp sayılmayacağını belirleyen en kısa uzunluk sınırıdır. Bu değerden kısa kalan desteksiz duvarlar köprü olarak değil, normal havada kalan eğim duvarı olarak basılır; bu değerden uzun olanlar ise köprüleme ayarlarıyla basılır.

Çok kısa mesafeler zaten normal ayarlarla da fazla sarkmadan geçilir. Bu kısa parçalarda köprüleme açıldığında [akış oranı](bridge_wall_material_flow.md) ve [hız](bridge_wall_speed.md) değiştiği için nozul dengesizleşip bazı yerlerde fazla, bazı yerlerde eksik plastik basabilir; ayrıca gereksiz yere [akışı erken kesme (Coasting)](bridge_wall_coast.md) ve sonrasında basınç toparlama hareketi yapar.

* **Artırırsan:** Kısa boşluklarda akış bozulmaz, baskı yüzeyi çok daha tutarlı ve temiz çıkar. Ancak değeri gereğinden fazla büyütürsen, normal akışla taşınamayacak kadar uzun boşluklarda sarkma başlar.
* **Azaltırsan:** Kısa boşluklar dahil her desteksiz duvarda köprüleme devreye girer; sarkmayı azaltabilir ama sık akış değişimi yüzünden duvarlarda pürüz ve iz riski artar.
