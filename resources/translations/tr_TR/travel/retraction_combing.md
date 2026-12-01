Parça İçinden Gezme Modu (Combing Mode)
====
Bu ayar, nozul bir yerden başka bir yere boşta geçerken dış duvarları kesip atlamak yerine parçanın kendi içinden dolaşmasını sağlar. Sıcak nozul dış duvarın üzerinden her geçtiğinde yüzeyde hafif bir çizik ya da yanık izi bırakır; parça içinden gezme özelliği bu izleri ve dışarıda görünen ipliklenmeyi azaltır.

Bu özellik tek başına modelin içinden dolaşmayı sağlarken, [Boşta Gezerken Basılı Parçalardan Kaçın](travel_avoid_other_parts.md) ayarının da model dışında diğer parçalara çarpmadan dolaşabilmesine zemin hazırlar.

![Combing kapalıyken nozul boşta geçerken dış duvarları keser](../../../articles/images/retraction_combing_off.png)
![Combing açıkken nozul duvarları kesmemek için içeriden dolanır](../../../articles/images/retraction_combing_on.png)

* **Açık olduğunda**: Başlangıç ve bitiş noktası arasında duvarlara değmeden içeriden bir yol varsa nozul geri çekme yapmadan doğrudan içeriden gider; hafif sızıntı olsa bile parçanın içinde kalır, dışarıdan görünmez. İki ayrı parça arasında geçiş yapılacaksa nozul önce iki parçanın en yakın olduğu kenara gelir, gerekirse ([geri çekme açıksa](retraction_enable.md)) filamenti geri çeker, karşıya geçip akışı tekrar başlatır ve içeriden hedefine ilerler. Parçadan parçaya geçerken diğer objelerden kaçınması için [Boşta Gezerken Basılı Parçalardan Kaçın](travel_avoid_other_parts.md) ayarının da açık olması gerekir.
* **Dezavantajı**: Nozul kestirmeden uçmak yerine içeriden dolaştığı için boşta gezme mesafesi uzar ve bazı modellerde baskı süresi biraz artabilir.

Açılır menüdeki seçenekler:
* **Off (Kapalı)**: Parça içinden gezme kapalıdır. Nozul hedefe her zaman dümdüz gider; bu düz yolda hiç duvar kesmiyorsa geri çekme de yapmaz.
* **All (Tümü)**: Nozul parçanın içindeyken duvarlara hiç dokunmadan dolaşır.
<!--if cura_version >= 4.12-->* **Not on Outer Surface (Dış Yüzey Hariç)**: Nozul duvarların yanı sıra en üst ve en alt görünür yüzeylerden de geçmemeye çalışır; böylece dışarıdan bakılan yüzeylerde çizik izi kalmaz. Yüzeyden kaçacak yol bulamazsa geri çekme yapar.
* **Not in Skin (Üst ve Alt Yüzeyler Hariç)**: Nozul hiçbir üst ve alt yüzey katmanından geçmez. Eski Cura sürümlerinden kalan bu seçenek, dışarıdan görünmeyen ara yüzeylerden bile kaçtığı için gereksiz yere daha çok geri çekme yapar ve yolu uzatır; bunun yerine "Not on Outer Surface" kullanmak daha mantıklıdır.<!--endif-->
<!--if cura_version < 4.12:* **Not in Skin (Üst ve Alt Yüzeyler Hariç)**: Nozul mümkün olduğunca üst ve alt yüzey katmanlarından geçmez, duvar kenarından dolaşarak özellikle üst yüzeydeki çizik izlerini azaltır. Kaçacak yol bulamadığı yerde yüzeyi kesmek yerine geri çekme yapar.-->
* **Within Infill (Sadece İç Dolgu İçinde)**: En katı seçenektir; nozul sadece iç dolgunun içinden geçer, hem dış hem iç duvarlara hem de üst ve alt yüzeylere hiç değmez. Nozulun ucu duvar kalınlığından geniş olduğu için iç duvara değmesi bile bazen dışarıdan iz yapabilir; bu mod onu da önler ama uygun yol sık sık kapanacağından çok daha fazla geri çekme yapar.
