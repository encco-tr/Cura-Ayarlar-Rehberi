Minimum İnce Duvar Çizgi Kalınlığı (Minimum Thin Wall Line Width)
====
Modeldeki çok ince detayları basarken nozulun kesik kesik plastik akıtmasını önlemek için çizgi kalınlığına alt sınır koyar; ince yerler gerekirse modelden biraz kalın olsa bile en az bu genişlikte basılır.

[Minimum Detay Boyutu](min_feature_size.md) çok düşük ayarlanırsa yazıcı aşırı ince detayları da basmaya çalışır. Nozul çapından biraz dar çizgi basmak mümkündür ama çok aşırı inceldiğinde filament akışı tutarsızlaşır. Bu ayar, modelin bu değerden dar kalan yerlerini belirlediğin alt sınır kalınlığında tek bir sağlam çizgiyle basarak baskının kopmasını önler.

* **Artırınca:** İnce detaylar orijinal modelden biraz daha kalın ve kaba çıkar (ölçü hassasiyeti düşer), ancak eksik plastik basma ve kopma ihtimali azalır.
* **Azaltınca:** İnce detaylar modele daha sadık çıkar, fakat yazıcının temiz akıtma sınırının altına inersen yüzey pürüzlenir ve çizgiler tutarsızlaşır.
* **İdeal değer:** Yazıcının akışı bozmadan temiz basabildiği en ince çizgi genişliği olmalıdır; pratikte genelde nozul çapı ile nozul çapının yarısı arasında bir değer iyi sonuç verir.
