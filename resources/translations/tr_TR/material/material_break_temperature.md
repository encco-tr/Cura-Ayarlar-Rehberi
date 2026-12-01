Koparma Sıcaklığı (Break Temperature)
====
Filament değişimi sırasında filamenti koparmadan hemen önce nozulun soğutulacağı sıcaklığı belirler.

İkinci ve üçüncü geri çekme aşamalarının arasında devreye giren bu soğutma işlemi şu avantajı sağlar:
- Nozul belirlenen sıcaklığa düşürülünce filament ucu sertleşir.
- Sertleşen filament son çekmede uzun bir tel gibi uzayıp besleyiciye dolanmaz, tek seferde temizce kopar.

![İlk olarak akıntıyı durdurmak için filament geri çekilir](../../../articles/images/filament_switch_anti_ooze.svg)
![İkinci aşamada kolay kopacak ince bir tel oluşturmak için filament yavaşça geri çekilir ve soğumaya bırakılır](../../../articles/images/filament_switch_break_preparation.svg)
![Üçüncü aşamada filamenti tamamen koparmak için hızlıca biraz daha geri çekilir](../../../articles/images/filament_switch_break.svg)

**Bu ayar Cura arayüzünde görünmez ve dilimleme sırasında kullanılmaz; yalnızca malzeme profillerinde yer alır.** Uyumlu yazıcılar, `M600` komutuyla yapılan filament değişimi prosedüründe bu sıcaklık değerini kullanır.
