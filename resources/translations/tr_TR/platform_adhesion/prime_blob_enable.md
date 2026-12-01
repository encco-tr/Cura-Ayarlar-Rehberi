Başlangıç Filament Topağı (Enable Prime Blob)
====
Bu ayar açıldığında Cura, ekstrüder ilk kez kullanılmadan hemen önce yazıcıya tabla üzerinde ufak bir filament topağı bırakması için komut gönderir. Böylece nozul içindeki basınç dengelenir ve baskıya temiz, düzenli bir akışla başlanır.

* **Açıksa:** Yazıcı baskıya geçmeden önce nozul akışını oturtur; etek çizgisi (Skirt) veya tutunma kenarlığı (Brim) basılırken akış eksikliği yaşanmaz.
* **Kapalıysa:** Yazıcı nozulu hazırlama işini etek çizgisi (Skirt) veya tutunma kenarlığı (Brim) sırasında yapar. Etek çizgisinin zaten asıl amacı budur; ancak tutunma kenarlığı kullanıyorsanız ilk çizgiler eksik akabileceği için kenarlığın tutunma gücü bir miktar düşebilir.
* **Uyumluluk notu:** Bu ayar G-code içine `M280` komutunu ekler ve **yalnızca Ultimaker 3 ve sonrası Ultimaker yazıcılarda** çalışır; diğer yazıcı profillerinde menüde görünmez.
