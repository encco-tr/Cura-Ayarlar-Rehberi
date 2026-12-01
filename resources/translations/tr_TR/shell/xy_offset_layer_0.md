İlk Katman Yatay Genişletme (Initial Layer Horizontal Expansion)
====
Sadece tablaya (veya alt tabana) basılan en ilk katmanı yatayda genişletir ya da daraltır. [Yatay Genişletme](xy_offset.md) ayarında olduğu gibi artı değerler ilk katmanı büyütür, eksi değerler ise içeri doğru küçültür.

![Orijinal model](../../../articles/images/xy_offset_layer_0_original.png)
![İlk katman içeri doğru daraltılmış](../../../articles/images/xy_offset_layer_0_enabled.png)

İlk katman sıcak tablaya iyi yapışsın diye genelde daha kalın ve akışkan basılır. Bu yüzden kenarlardan dışarı taşarak tabanda "fil ayağı" (ilk katmanın tabana yayılması) denen çıkıntıyı oluşturabilir.

* **Küçük eksi (-) değer verirseniz:** İlk katmanı baştan biraz dar basarak fil ayağı taşmasını önlersiniz; özellikle tabandan birbirine geçecek parçalarda alt kenar tertemiz çıkar.
* **Büyük artı (+) değer verirseniz:** İlk katmanı dışarı taşırarak alt taban (Raft) gibi yöntemlerle birlikte kullanılabilecek yapay bir tutunma kenarı oluşturur. Ancak bu durumda ilk katmandaki üst ve alt yüzey alanı da genişleyeceği için ikinci katman duvarlarının altında fazladan taban yüzeyi kalacağını unutmayın.
* **Tutunma kenarlığı (Brim) ile birlikte açmayın:** Zaten Brim ilk katmanın etrafını geniş bir kenarlıkla sardığı için bu ayarı Brim ile birlikte kullanmanın bir faydası yoktur.
