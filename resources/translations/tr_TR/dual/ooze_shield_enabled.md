Sızıntı Kalkanını Etkinleştir (Enable Ooze Shield)
====
Çift veya çoklu nozullu yazıcılarda, o an çalışmayan sıcak nozulun ucundan sızan plastiğin modele bulaşmasını engellemek için modelin etrafına ince bir koruma duvarı örer.

Çoklu baskıda boşta bekleyen nozul hâlâ sıcak olduğu için içindeki filament yavaş yavaş dışarı sızabilir. Bu kalkan, nozul modele girmeden hemen önce o sızıntıyı yakalayıp sıyırır.

![Sızıntı kalkanı her katmanda ilk çalışan nozulla basılır ve iki nozullu baskılarda katman katman değişen bir desen oluşturur](../../../articles/images/ooze_shield.png)
![Sızıntı kalkanı için ayarlanabilen ölçüler](../../../articles/images/ooze_shield.svg)

**Nasıl çalışır ve nelere dikkat etmeli?**
* **Yüksekliği:** Sadece nozul değişimi yapılan en son katmana kadar basılır. Ondan sonraki katmanlarda diğer nozul devreye girmeyeceği için kalkan da durur.
* **Malzeme uyumu:** Kalkan her katmanda ilk basıma başlayan nozulla örüldüğü için bir katman 1. nozulla, sonraki katman 2. nozulla basılır. Birbirine iyi yapışmayan iki farklı malzeme (örneğin PLA ve TPU/PVA gibi) kullanıyorsan kalkan katmanlar arasından ayrılıp bozulabilir.
* **Temizliği:** Tek sıra ince bir duvar olduğu ve modelden ayrı durduğu için baskı bitince iz bırakmadan kolayca kırılıp çıkarılır.
* **Maliyet:** Ekstra filament harcar ve baskı süresini bir miktar uzatır, ancak çift renkli/malzemeli baskılarda yüzey temizliğini ciddi ölçüde artırır.
