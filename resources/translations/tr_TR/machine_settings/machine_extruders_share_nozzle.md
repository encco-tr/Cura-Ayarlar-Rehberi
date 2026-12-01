Ekstrüderler Aynı Nozulu Paylaşır (Extruders Share Nozzle)
====
Yazıcında birden fazla filament besleyici olmasına rağmen hepsinin aynı tek nozuldan aktığını bu ayarla belirtirsin. Cura da buna göre ilk akış ve malzeme geçiş stratejisini değiştirir.

* **Açıksa:** Normalde Cura [başlangıç G-kodundan](machine_start_gcode.md) sonra tüm filamentlerin nozul ucunda hazır beklediğini varsayar. Tek nozulda bu mümkün olmadığı için (aynı anda nozul içinde tek filament bulunabilir), baskı başındaki klasik [ilk akış damlası](../platform_adhesion/prime_blob_enable.md) veya fazladan etek çizgisi (Skirt) yerine tam bir malzeme değişimi yapar gibi temizleme uygular; açıksa [temizleme kulesi](../dual/prime_tower_enable.md) üzerinden ilk akışı temizler.
* **Isıtıcı ayarını unutma:** Tüm ekstrüderler tek nozulu paylaşıyorsa büyük ihtimalle [aynı ısıtıcıyı da paylaşıyordur](machine_extruders_share_heater.md). Cura bu iki ayarı birbirine otomatik bağlamaz; tek nozul ve tek ısıtıcılı bir sistemin varsa ikisini birden açmalısın.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez. Tercihler penceresindeki yazıcı listesinden "Makine Ayarları" bölümüne girip kutucuğu işaretleyerek etkinleştirebilirsin.**
