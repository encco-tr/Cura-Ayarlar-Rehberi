Küçük Detay Maksimum Uzunluğu (Small Feature Max Length)
====
Vida deliği gibi küçük parçaların ve deliklerin ölçüsünün şaşmaması genelde çok önemlidir. Bu ayar, çevre uzunluğu girdiğiniz değerden kısa olan küçük delik ve detayların daha yavaş ve hassas basılmasını sağlar.

Çevresi bu değerin altında kalan hatların baskı hızı [Küçük Detay Hızı](small_feature_speed_factor.md) oranıyla çarpılır (genelde yavaşlatılır). Sadece yuvarlak delikleri hedefleyen [Küçük Delik Maksimum Boyutu](small_hole_max_size.md) ayarının aksine her türden küçük şekle uygulanabilir.

* **Neden yavaşlatmak gerekir?** Küçük ve keskin dönüşlü deliklerde nozul hızlı dönerken sıcak plastik de nozulun peşinden içe doğru çekilir ve deliğin çapı olması gerekenden dar çıkar. Hızı düşürmek hem plastiğin yerine oturmasına zaman tanır hem de bu çekme kuvvetini azaltır.
* **Artırırsanız:** Daha büyük delikler ve hatlar da "küçük detay" kapsamına girip yavaş basılır. Ölçü doğruluğu artar ama toplam baskı süresi biraz uzar.
* **Azaltırsanız:** Sadece çok ufak detaylar yavaşlatılır; baskı daha hızlı biter ama orta-küçük deliklerde daralma riski artar.
