Sızıntı Kalkanı Açısı (Ooze Shield Angle)
====
Çift nozullu baskılarda modelin etrafına örülen sızıntı kalkanının, modelin girinti ve çıkıntılarını takip ederken en fazla kaç derece eğilebileceğini belirler.

Kalkanın sızıntıyı yakalayabilmesi için modele yakın durması gerekir. Ancak modelde yatay çıkıntılar varsa, kalkan da bunu birebir takip etmeye çalışırken aşırı yatıklaşıp çökebilir. Bu ayar kalkanın ne kadar dik veya eğimli gideceğini sınırlar.

![Sızıntı kalkanı modelin alt ve üst yatay kısımlarına yapışmak yerine belirtilen açıdan daha dik gitmez](../../../articles/images/ooze_shield.svg)

**Değeri değiştirince ne değişir?**
* **0° yapınca:** Kalkan modelin etrafında hiç eğilmeden dümdüz dik bir duvar gibi yükselir. En sağlam ve devrilme riski en düşük seçenek budur; fakat modelin içe giren kısımlarından uzak kalabilir.
* **90° yapınca:** Kalkan modelin tüm şeklini birebir takip eder. Modele hep çok yakın kaldığı için nozuldan damlayacak plastiği en iyi şekilde yakalar, ama dik açılı veya aşırı eğimli yerlerde kalkan çökebilir.
* **Pratik tavsiye:** Teoride [Destek Sarkma Açısı](../support/support_angle.md) ile aynı değeri kullanmak mantıklı görünse de sızıntı kalkanı tek sıra ince bir duvardır; bu yüzden çok zayıftır ve kalkmaya müsaittir. Kalkanın katmanlar arasından ayrılmaması için normalde desteklerde kullandığından biraz daha küçük (daha dik) bir açı seçmek daha güvenlidir.
