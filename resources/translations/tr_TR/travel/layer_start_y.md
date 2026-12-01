Katman Başlangıç Y Noktası (Layer Start Y)
====
Aynı katmanda basılacak birden fazla parça varsa, Cura bunların sırasını optimize eder ve parçaların yeni katmandan önce soğuyabilmesi için her katmanda aşağı yukarı aynı sırayı izler. [Katman Başlangıç X Noktası](layer_start_x.md) ve bu ayar birlikte her katmanda ilk hangi parçadan başlanacağını belirler: Verdiğin X-Y koordinatına en yakın parça ilk basılır.

* **Z dikiş izinden farklıdır:** Katman birleşim izi (dikiş izi) ayarları tek bir parçanın dış duvarına nereden başlanacağını seçer; bu ayar ise tablada ilk hangi parçanın basılacağını seçer.
* **Boşta gezinmeyi ve sızmayı azaltır:** Yazıcın yeni katmana başlarken veya nozul değiştirirken kafa belirli bir noktada bekliyorsa, bu koordinatları baskı kafasının hazır olduğu konuma ayarlaman boşta gezinme hareketlerini ve plastik sızmasını azaltır.
* **Koordinat sistemine dikkat:** Buradaki değerler Cura'nın tablada model yerleştirirken gösterdiği koordinatlara göre değil, doğrudan G-code koordinat sistemine göre girilir.
