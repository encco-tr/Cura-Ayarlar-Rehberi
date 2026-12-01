Destek Yerleşimi (Support Placement)
====
Bu ayar, desteğin nerelerin üzerine kurulabileceğini belirler: her yere (modelin üstü dahil) mi, yoksa sadece doğrudan baskı tablasına değen yerlere mi?

![Destek, havada kalan tüm eğimler için oluşturulur](../../../articles/images/support_type_everywhere.png)
![Destek yalnızca doğrudan baskı tablasına basabildiği yerlerde oluşturulur](../../../articles/images/support_type_touching_buildplate.png)

İki seçeneğin farkları şunlardır:
* **Her Yerde (Everywhere):** Havada kalıp sarkabilecek tüm çıkıntılar eksiksiz desteklenir ve baskı daha garantili olur. Ancak destek, alttaki modelin yüzeyine de basabileceği için söküldüğünde parçanın üstünde iz ve pürüz bırakabilir.
* **Tablaya Değenler (Touching Buildplate):** Destek sadece baskı tablasının üzerinden yükselir, modelin yüzeyine hiç basmaz ve yüzey temiz kalır. Fakat tabladan ulaşılamayan iç ya da üst çıkıntılar desteksiz kalabilir.

**Pratik ipucu:** Sadece tablaya değen destek kullanırken modelin üst kısımlarına da ulaşmak için [konik desteği açıp](support_conical_enabled.md) [Konik Destek Açısı](support_conical_angle.md) değerine eksi (-) bir açı verebilirsiniz; böylece destek modelin etrafını sararak yükselir. Alternatif olarak ağaç destek de kullanabilirsiniz.
