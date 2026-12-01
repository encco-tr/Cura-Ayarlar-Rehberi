Spagetti Dolgu İç Boşluğu (Spaghetti Inset)
====
Bu ayar, spagetti iç dolgunun her yöne eşit şekilde yayılabilmesi için dış duvarlarla arasında bırakılacak güvenlik mesafesini belirler.

Çalışma mantığı [iç dolgu bindirmesi](../infill/infill_overlap_mm.md) ayarına çok benzer (bindirmeyi bu değerin eksilisi yaparsan nozul aynı alanda gezer). Ancak önemli bir farkı vardır: bindirmeyi azaltmak basılan toplam dolgu miktarını düşürürken, bu ayarı değiştirmek toplam dolgu hacmini azaltmaz.

* **Değeri çok küçük tutarsan:** Esnek baskıda aşağı sarkan spagetti teller tabana inmeden dış duvarlara yapışır ve yanlarda kaba topaklar oluşturur. Döküm nozulu kullanıyorsan malzeme dış duvarların üstünden taşabilir.
* **Değeri çok büyük yaparsan:** Tüm dolgu tam ortada toplanır, kenarlara yaklaşmaz; bu da parçanın yan kısımlarının desteksiz ve zayıf kalmasına yol açar.
