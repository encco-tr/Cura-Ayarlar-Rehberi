Kademeli Destek Basamak Yüksekliği (Gradual Support Infill Step Height)
====
Kademeli destek (Gradual Support) açıkken desteğin yoğunluğu üstten alta doğru kademeli olarak azalır ve her basamakta yarıya düşer. Bu ayar, desteğin iki kez seyreltildiği noktalar arasındaki dikey yüksekliği belirler.

![1 mm basamak yüksekliği](../../../articles/images/gradual_support_infill_step_height_1mm.png)
![3 mm basamak yüksekliği](../../../articles/images/gradual_support_infill_step_height_3mm.png)

Kademeli destekte yoğunluk azaldığı için bazı destek çizgilerinin ilk katmanı mecburen havada asılı kalır ve sadece kenarlardan tutunur. Üstüne gelen katmanlar ortadan hafifçe saksa da katman ilerledikçe yapı kendini toparlar. Basamak yüksekliği yeterince büyükse, bir sonraki seyreltme gelene kadar destek tekrar sağlamlaşmış olur.

- **Azalttığında:** Destek daha kısa mesafede hızla düşük yoğunluğa iner. Bu da filamentten ve baskı süresinden tasarruf sağlar.
- **Artırdığında:** Bir sonraki seyreltme başlamadan önce desteğin kendini toparlayıp sağlamlaşması için daha fazla katman alanı kalır. Baskı güvenilirliği artar.
