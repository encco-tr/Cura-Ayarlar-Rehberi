Destek Parçası Çizgi Sayısı (Support Chunk Line Count)
====
Destek yapısı [küçük parçalara bölündüğünde](support_skip_some_zags.md), tek bir destek bloğunun kaç çizgiden oluşacağını belirler.

![Her destek parçası 8 çizgiden oluşuyor](../../../articles/images/support_skip_some_zags.png)

* **Azaltınca (küçük parçalar):** Modele değen alan küçüldüğü için desteği kırmak kolaylaşır ve daha az güç gerektirir. Ancak sökülecek parça sayısı çoğalır; normalde tek seferde kolayca çıkan bir desteği tek tek koparmak zorunda kalıp daha fazla uğraşabilirsin.
* **Çok küçültünce (risk):** Desteğin bütünlüğü zayıflar ve destek deseni tekil çizgilere benzemeye başlar. Bu da desteğin baskı sırasında devrilme riskini artırır; devrildiği bölgelerde ipliklenme artar ve sarkma kalitesi bozulur.
* **Artırınca (büyük parçalar):** Destek daha sağlam durur ve devrilme riski düşer ama modele daha geniş bir alandan tutunduğu için sökmek zorlaşabilir.
