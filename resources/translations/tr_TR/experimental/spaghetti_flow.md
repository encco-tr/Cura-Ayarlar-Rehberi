Spagetti Dolgu Akışı (Spaghetti Flow)
====
Bu ayar, [spagetti iç dolgu](spaghetti_infill_enabled.md) açıkken iç dolgunun gerçekte ne kadar yoğun ve sert olacağını doğrudan kontrol eder.

Normal bir baskıda [dolgu yoğunluğu](../infill/infill_sparse_density.md) sadece [dolgu çizgileri arası mesafeyi](../infill/infill_line_distance.md) sıklaştırır, [dolgu çizgi genişliği](../resolution/infill_line_width.md) ise sabit kalır. Spagetti dolguda ise bu ayarda belirlediğin hacim oranını yakalamak için hem çizgi mesafesi hem de çizgi genişliği birlikte ayarlanır.

* **Akışı artırırsan:** Dolgu çizgileri kalınlaşır. Esnek filamentlerde parça içi daha tok ve sert olur. Döküm (kalıp doldurma) amaçlı kullanıyorsan içi boşluksuz doldurmak için %100 civarına ayarlaman gerekir; malzeme donarken çekme veya genleşme yapıyorsa oranı ufakça değiştirebilirsin.
* **Akışı azaltırsan:** Esnek parçalarda daha yumuşak bir iç yapı elde edersin. Ancak akışı çok fazla düşürürsen filament eşit dağılmaz; dibe çöküp altta yığın oluşturur ve parçanın üst kısmı desteksiz kalır.

**Bu değer ayrıca [iç dolgu akışı](../material/infill_material_flow.md) ayarıyla çarpılarak uygulanır.**
