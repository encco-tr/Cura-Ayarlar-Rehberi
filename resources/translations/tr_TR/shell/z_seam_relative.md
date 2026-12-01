Göreli Z Dikiş İzi (Z Seam Relative)
====
Dikiş izini elle belirli bir noktaya yerleştirdiğinizde, girdiğiniz koordinatların tüm tablaya göre değil her modelin kendi merkezine göre hesaplanmasını sağlar.

![Kapalı: Koordinatlar tablanın ortasındaki sabit bir noktayı gösterir, bu yüzden tüm beyaz dikiş izleri ortaya doğru bakar](../../../articles/images/z_seam_relative_disabled.png)
![Açık: Koordinatlar modele göredir, bu yüzden her kopyada beyaz izler aynı köşede çıkar](../../../articles/images/z_seam_relative_enabled.png)

* **Kapalıyken:** Verdiğiniz koordinat tabladaki sabit bir yeri (örneğin yazıcının arkasını) gösterir. Tablaya aynı modelden yan yana kopyalar dizerseniz her kopyanın dikiş izi o sabit noktaya bakan farklı köşelerinde oluşur.
* **Açıkken:** Aynı modelden birden fazla çoğaltsanız bile tabladaki yerlerinden bağımsız olarak hepsinin dikiş izi tam olarak aynı köşeye denk gelir ve tüm kopyalar birebir aynı görünümle basılır.
* Bu ayar yalnızca [Z Dikiş İzi Hizalama](z_seam_type.md) seçeneği "Kullanıcı Belirtmeli" olduğunda çalışır.
