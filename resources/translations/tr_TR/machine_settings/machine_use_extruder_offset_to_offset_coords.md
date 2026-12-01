Ekstrüder Kayması ile Konumlandırma (Offset with Extruder)
====
Cura'nın G-code koordinatlarını yazıcı kafasının sabit referansına göre mi, yoksa o an aktif olan nozulun ucuna göre mi hesaplayacağını seçmeni sağlar.

Tek nozullu yazıcılarda kafa ile nozul zaten aynı koordinat sistemindedir; `[50,50]` komutu nozul ucunu tam o noktaya götürür. Ancak kafada yan yana duran birden fazla nozul varsa durum değişir:

* **Açarsan:** Yazıcın hangi nozulu seçerse seçsin kafayı aynı yere götürüyor ve aktif nozul aradaki mesafe kadar (örneğin 18 mm sağda olduğu için `[68,50]` noktasına) kayarak basıyorsa bu ayarı açmalısın. Böylece Cura nozullar arası mesafeyi G-code koordinatlarına kendisi ekler.
* **Kapatırsan:** Yazıcının kendi yazılımı (firmware) aktif nozul değiştiğinde kafayı otomatik kaydırıp nozul ucunu doğrudan G-code'daki `[50,50]` noktasına getiriyorsa bu ayarı kapalı bırakmalısın.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
