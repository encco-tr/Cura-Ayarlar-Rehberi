Tüm İç Boşlukları Kapatma (Remove All Holes)
====
Özellikle enjeksiyon kalıp için tasarlanmış modellerin içinde dışarıdan görünmeyen gizli boşluklar bulunabilir. Bu ayarı açtığında Cura modelin içindeki tüm kapalı boşlukları yok sayıp doldurur.

![Ortasında gizli boşluk bulunan model](../../../articles/images/meshfix_union_all_remove_holes_disabled.png)
![Ayar açıldığında iç boşluğun tamamen kapatılması](../../../articles/images/meshfix_union_all_remove_holes_enabled.png)

* **Neden açmalısın?** Malzeme tasarrufu için açılan bu iç boşluklar 3D yazıcıda sorun çıkarır; çizgi genişliğinin katı olmayan ince duvarlar düzgün basılmaz ve altında iç dolgu olmayan üst yüzey içeri doğru sarkabilir.
* **Açınca ne değişir?** Modeli 3D programda düzenlemeye gerek kalmadan tek parça dolu gibi kabul eder; iç dolguyu dilimleyicinin yönetmesini sağlayarak daha temiz ve sağlam bir baskı alırsın.
* **Sınırı nedir?** Cura sadece yatayda her tarafı tamamen kapalı olan boşlukları kapatır. Üstten veya alttan açık olan deliklere dokunmaz; bu yüzden modelin altına ya da üstüne baktığında o açıklıklar görünmeye devam edebilir.
