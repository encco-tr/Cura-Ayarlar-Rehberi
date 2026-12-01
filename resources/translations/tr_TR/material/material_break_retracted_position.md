Koparma Geri Çekme Konumu (Break Retracted Position)
====
Filament değişimi sırasında filamenti nozul içinde kalan erimiş kalıntıdan tamamen ayırmak için yapılan üçüncü ve son geri çekmenin nereye kadar yapılacağını belirler.

Bu aşamada şunlar hedeflenir:
- Nozulun ucundaki erimiş plastik parçası dışarı çekilemez; ancak geri çekilen filamentin ucunda uzun bir ip de kalmamalıdır.
- Uçta ince bir tel kalırsa filament çıkarılırken besleyici dişlilerine dolanıp sıkışabilir.
- İlk iki hazırlık aşamasının ardından yapılan bu son çekme hareketi, filamenti ucundan temiz bir şekilde koparır.

![İlk olarak akıntıyı durdurmak için filament geri çekilir](../../../articles/images/filament_switch_anti_ooze.svg)
![İkinci aşamada kolay kopacak ince bir tel oluşturmak için filament yavaşça geri çekilir ve soğumaya bırakılır](../../../articles/images/filament_switch_break_preparation.svg)
![Üçüncü aşamada filamenti tamamen koparmak için hızlıca biraz daha geri çekilir](../../../articles/images/filament_switch_break.svg)

**Bu ayar Cura arayüzünde görünmez ve dilimleme sırasında kullanılmaz; yalnızca malzeme profillerinde bulunur.** Cura'nın malzeme formatını destekleyen yazıcılar, `M600` gibi filament değişim komutlarında bu konumu kullanır.
