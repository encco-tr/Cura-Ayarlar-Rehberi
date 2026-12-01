Minimum Katman Süresi (Minimum Layer Time)
====
Bir katmanın en az kaç saniyede basılacağını belirler; yazıcı hiçbir katmanı bu süreden daha kısa sürede bitiremez.

Amaç, yeni plastik basılmadan önce alttaki katmanın yeterince soğuyup sertleşmesini sağlamaktır. Aksi halde sıcak katmanlar üst üste biner ve parça yumuşayıp sarkar.

![Hangi fan hızının nerede kullanıldığını gösteren grafik](../../../articles/images/cool_fan_speed.svg)

**Bu ayar nasıl çalışır ve neyi değiştirir?**
* **Fan hızını artırır:** Bir katman [Normal/Maksimum Fan Hızı Eşiği](cool_min_layer_time_fan_speed_max.md) süresinden daha kısa sürüyorsa fan devri yavaş yavaş [Maksimum Fan Hızı](cool_fan_speed_max.md) değerine çıkar. Katman süresi bu minimum değere yaklaştıkça fan tam güç üfler.
* **Baskıyı yavaşlatır:** Katman bu süreden erken bitecek gibiyse, yazıcı toplam süreyi tutturmak için baskı hızını otomatik düşürür.
* **Hız yetmezse bekletir:** Yazıcı [Minimum Baskı Hızı](cool_min_speed.md) sınırına kadar yavaşladığı halde katman hâlâ çok çabuk bitiyorsa, katman sonunda bekler ve ayarlıysa kafayı yukarı kaldırır.
* **Süreyi artırınca:** Güçlü fanı olan veya düşük sıcaklıkta basılan malzemelerde sarkma azalır. Fakat değeri gereğinden fazla artırırsan nozul çok sık yavaşlar; bu da sıcak ucun plastiğin üstünde gereksiz yere oyalanıp yüzeyi eritmesine, topaklanma ve izlere yol açar.
* **Süreyi azaltınca:** Baskı süresi kısalır ancak küçük ve ince bölümler soğumadan üstüne katman bindiği için erime ve sarkma riski artar.
