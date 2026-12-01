Akışa Bağlı Nozul Soğuma Hızı Çarpanı (Extrusion Cool Down Speed Modifier)
====
[Otomatik Sıcaklık](../experimental/material_flow_dependent_temperature.md) ayarı açıkken, hızlı filament basarken nozulun kaybettiği ısıyı hesaplayıp baskı sıcaklığını buna göre artırmayı sağlar.

Arka planda şöyle çalışır:
- Soğuk filament nozul haznesine girip erirken nozuldan ısı çeker; ne kadar hızlı plastik basarsanız nozul o kadar çabuk soğur.
- Sıcaklık sensörü tam nozul ucunda olmadığı için, iyi bir PID kalibrasyonu olsa bile baskı sırasında nozul ucu boştaki halinden biraz daha serin kalır.
- Bu değeri artırdığınızda Cura, hızlı akış anlarında G-code içindeki hedef sıcaklığı daha fazla yükselterek soğumayı telafi eder; ideal değer nozul tasarımına, filamentin ısı tutma kapasitesine ve akış hızına göre değişir.
