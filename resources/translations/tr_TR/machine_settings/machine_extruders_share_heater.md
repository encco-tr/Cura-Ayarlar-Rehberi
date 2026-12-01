Ekstrüderler Aynı Isıtıcıyı Paylaşır (Extruders Share Heater)
====
Yazıcındaki tüm filament yollarının tek bir ortak ısıtıcı blokla ısındığını Cura'ya bu ayarla bildirirsin. Özellikle birden fazla filamentin tek bir karıştırıcı nozula girdiği (mixing) yazıcılarda bu ayarın açık olması gerekir.

* **Açıksa:** Cura, o an pasif olan ekstrüder için soğutma komutu göndermez ve nozulun sıcaklığını [bekleme sıcaklığına](../material/material_standby_temperature.md) düşürmez; böylece aktif filament sorunsuz basmaya devam eder.
* **Tek ısıtıcılı yazıcıda kapalı kalırsa:** Cura aynı anda bir filamenti ısıtmaya çalışırken diğerini bekleme sıcaklığına çekmeye çalışır. Bu da ya sadece ilk filamentin sıcaklığında takılı kalmana ya da tüm baskıyı düşük bekleme sıcaklığında yapmaya kalkmana yol açar.
* **Önemli not:** Bu ayar yalnızca ısıtıcının ortak olduğunu söyler; nozulun da ortak olduğunu otomatik varsaymaz. Tek nozul kullanıyorsan [Ekstrüderler Aynı Nozulu Paylaşır](machine_extruders_share_nozzle.md) ayarını da ayrıca açmalısın.

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez. Tercihler ekranındaki yazıcı listesinden "Makine Ayarları" kısmına girip ilgili kutucuğu işaretleyerek açabilirsin.**
