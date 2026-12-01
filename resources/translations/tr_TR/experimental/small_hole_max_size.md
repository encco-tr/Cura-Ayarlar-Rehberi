Küçük Delik Üst Sınırı (Small Hole Max Size)
====
Bu ayar, parçadaki vida deliği gibi küçük ve ölçü hassasiyeti kritik delikleri daha yavaş basarak tam ölçüsünde çıkmasını sağlar.

Yuvarlak bir deliğin çapı burada girdiğin değerden küçükse, o deliğin çevresi [Küçük Özellik Hızı (Small Feature Speed)](small_feature_speed_factor.md) çarpanıyla (genelde daha yavaş) basılır. Yuvarlak olmayan deliklerde ise çevre uzunluğu, bu çaptaki bir dairenin çevresinden kısaysa hız düşürülür. Dilimleme sırasında asıl sınır olarak kullanılan [Küçük Özellik Azami Uzunluğu (Small Feature Max Length)](small_feature_max_length.md) ayarına da göz atabilirsin.

Küçük delikleri hızlı dönerken nozul sıcak plastiği içeri doğru çeker; bu yüzden özellikle vida delikleri olması gerekenden dar çıkar. Hızı düşürdüğünde plastiğin yerine oturması için zaman kalır ve çekme azaldığı için delikler gerçek ölçüsüne çok daha yakın çıkar.

* **Değeri artırırsan:** Daha büyük delikler ve daha fazla duvar sırası "küçük özellik" kapsamına girip yavaş basılır. Deliklerin ölçü doğruluğu artar ama toplam baskı süresi uzar.
* **Değeri azaltırsan:** Sadece çok ufak delikler yavaşlatılır. Baskı daha hızlı biter ancak orta boy deliklerde daralma görülebilir.
