Akış Hızı Telafisi Maksimum Sapma Sınırı (Flow Rate Compensation Max Extrusion Offset)
====
Marlin'deki [Linear Advance](http://marlinfw.org/docs/features/lin_advance.html) mantığına benzer çalışan akış hızı telafisinin, nozul basıncını dengelemek için filamenti normal konumundan en fazla ne kadar ileri itebileceğini veya geri çekebileceğini sınırlar.

Akış telafisi açıkken ekstruder motoru baskı boyunca sürekli ekstra ileri-geri hareketler yapar. Bu hareketler büyüdüğünde yazıcı kafası motorun yetişebilmesi için yer yer yavaşlamak zorunda kalır.
* **Sınırı düşürünce:** Filamentin aşırı ileri-geri oynaması engellenir, böylece yazıcı kafasının yavaşlayıp köşelerde veya kısa çizgilerde duraksamasının önüne geçilir. Ancak buna karşılık akış telafisinin etkisi zayıflar.
* **Sınırı artırınca:** Telafi sistemi daha serbest çalışıp basınç değişimlerini daha güçlü dengeler, fakat yazıcı kafasında yavaşlama ve baskı süresinde uzama görülebilir.
