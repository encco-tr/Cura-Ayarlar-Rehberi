Duvar Basım Sırası (Wall Ordering)
====
Duvar sıralarının içeriden dışarıya doğru mu, yoksa en dış duvardan başlayıp içeri doğru mu basılacağını belirler.

![Önce iç duvarlar, sonra en dış duvar basılıyor](../../../articles/images/outer_inset_first_disabled.gif)
![Önce en dış duvar, sonra iç duvarlar basılıyor](../../../articles/images/outer_inset_first_enabled.gif)

Seçimine göre baskıda şunlar değişir:
* **Dıştan içe (Outer Before Inner / Önce dış duvar):**
  * **Ölçü doğruluğu artar:** Yan yana basılan duvarlar (özellikle çizgi kalınlığı nozul çapından darsa) birbirini hafifçe yana iter. Önce dış duvar basılıp soğuduğu için arkadan gelen iç duvar onu dışa doğru itemez; dış ölçüler çok daha net çıkar.
  * **İç dolgu izi dışarı vurmaz:** Eğer iç dolgu duvarlardan önce basılıyorsa, dolgu çizgileri iç duvarları, iç duvarlar da en dış duvarı iterek yüzeyde dolgu deseni izi bırakabilir. Dış duvar önce basıldığında sertleşmiş olduğu için bu iz azalır.
* **İçten dışa (Inner Before Outer / Önce iç duvar):**
  * **Havada kalan eğimlerde (overhang) çok daha iyidir:** Eğimli çıkıntılarda en dış duvarın altı kısmen boştur. Önce iç duvar basılırsa, en dış duvar yan taraftan o iç duvara tutunarak sarkmadan basılabilir. Dış duvarı önce basarsan tutunacağı bir yan duvar olmaz ve sarkma artar.
* **Tek sayıda duvar varsa:** Toplam duvar sayısı tekse (örneğin 3 duvar), en ortadaki duvar sırası her zaman en son basılır.
