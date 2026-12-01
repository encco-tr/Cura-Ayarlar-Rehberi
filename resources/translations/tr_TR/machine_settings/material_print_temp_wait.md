Nozul Isınmasını Bekle (Wait for Nozzle Heatup)
====
İlk katmanın [nozul sıcaklığı](../material/material_print_temperature_layer_0.md), [baskının geri kalanındaki sıcaklıktan](../material/material_print_temperature.md) farklı olabilir. Bu ayar açıksa yazıcı, baskıya devam etmeden önce nozulun hedef sıcaklığa ulaşmasını bekler.

- Adında sadece ısınma geçse de, hedef sıcaklığa inmek gerekiyorsa nozulun soğumasını da aynı şekilde bekler.
- [Başlangıç Baskı Sıcaklığı](../material/material_initial_print_temperature.md), [Bitiş Baskı Sıcaklığı](../material/material_final_print_temperature.md) veya [Bekleme Sıcaklığı](../material/material_standby_temperature.md) gibi diğer sıcaklık geçişlerinde yazıcı beklemez.
- [Parça parça baskı](../blackmagic/print_sequence.md) modunda bir sonraki nesnenin ilk katmanına geçerken nozul tekrar ilk katman sıcaklığına gelene kadar bekler.

**Bu bir makine ayarı olduğu için ayarlar listesinde normalde görünmez.**
