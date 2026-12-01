Hava Akımı Kalkanı (Enable Draft Shield)
====
Bu ayar açıldığında yazıcı, baskının etrafına ince bir koruma duvarı örerek parçayı odadaki soğuk hava akımlarından ve rüzgardan korur.

![Modelin etrafında örülen hava akımı kalkanı](../../../articles/images/draft_shield_enabled.png)

Bazı yazıcılar ve filamentler (özellikle ABS gibi malzemeler) ortam sıcaklığına karşı çok hassastır. Gece boyu süren bir baskıda odanın soğuması veya kapı-pencere esintisi baskıyı bozabilir. Hava akımı kalkanı, modelin etrafında küçük ve kapalı bir alan oluşturarak sıcaklığı içeride tutan basit bir "ısıtmalı kabin" görevi görür.

Kalkan, modelle birlikte katman katman basılır. Çift veya çoklu ekstruder kullanıyorsan her katmanda kalkanı o katmana ilk başlayan nozul basar ve bu durum katmandan katmana değişir.

Bu ayarı açtığında baskında şu değişiklikler olur:
* **Sıcaklık sabit kalır:** Oda sıcaklığındaki dalgalanmalardan kaynaklanan katman izleri (bantlaşma) ve tabladan kalkma riski azalır.
* **İçerideki ısı yükselir:** Sıcak hava dışarı kaçamadığı için kalkanın içi normalden daha sıcak olur. Bu durum özellikle PLA gibi malzemelerde ipliklenmeyi ve havada kalan eğimlerde sarkmayı artırabilir.
* **Parça soğutma fanı zayıflar:** Kalkan, yazıcı kafasındaki fanların üflediği havayı da keser. Fanların daha rahat çalışması için [kalkan mesafesini](draft_shield_dist.md) artırabilirsin.
* **Sızıntıyı temizler:** Yazıcı kafası modelin üzerine geçerken nozul ucundaki fazla plastik kalkana sürtünerek temizlenir; yani bir nevi [Sızıntı Kalkanı (Ooze Shield)](../dual/ooze_shield_enabled.md) gibi çalışır.
* **Nozulu hazırlar:** Her katmanda modelden önce basıldığı için plastik akışını düzenleyen bir [Temizleme Kulesi (Prime Tower)](../dual/prime_tower_enable.md) işlevi görür. Ancak 2'den fazla ekstruder varsa hepsi kalkanda kullanılmayacağı için bu avantaj yalnızca 2 ekstruderli baskılarda geçerlidir.
