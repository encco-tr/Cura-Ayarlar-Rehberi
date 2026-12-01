Yıldırım Dolgu Eğim Açısı (Lightning Infill Overhang Angle)
====
Yıldırım (Lightning) iç dolgu, modelin sadece üst tarafındaki havada kalan eğimleri içeriden destekler. Bu ayar, üst yüzeyin kaç derecelik eğimden itibaren alttan destekleneceğini belirlemeni sağlar.

![30°'ye kadar olan eğimler desteksiz bırakılmış](../../../articles/images/lightning_infill_support_angle_30.png)
![70°'ye kadar desteksiz bırakılınca kürenin sadece en tepesi desteklenmiş](../../../articles/images/lightning_infill_overhang_angle_70.png)

Açıyı artırdıkça üretilen iç dolgu miktarı azalır; çok dik olmayan üst yüzeyler alttan desteklenmez:
* **Artıları:** Baskı süresini kısaltır ve filament tasarrufu sağlar.
* **Eksileri:** Üst yüzey yer yer sarkabilir; bu da [üst yüzeyde kabarma / çökme izi](../troubleshooting/pillowing.md) veya pürüzlü bir doku oluşturabilir.
* **Farkı:** Ana ayar olan [Yıldırım Dolgu Destek Açısı](lightning_infill_support_angle.md) ayarının aksine, bu seçenek iç dolgunun kendi dallarının eğimini değiştirmez.
