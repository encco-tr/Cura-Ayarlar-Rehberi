Koparma Hazırlığı Geri Çekme Hızı (Break Preparation Retraction Speed)
====
Filament değişimi sırasında eski filamenti koparmaya hazırlarken, ucunu ince bir tel haline getirmek için yapılan ikinci aşama geri çekme hızını ayarlar.

Hız ayarı şu etkiyi sağlar:
- İkinci aşamada filament kontrollü ve yavaş bir hızla geri çekilerek ısıtıcı bölgenin dışına doğru ince bir tel gibi uzatılır.
- Soğuyup sertleşen bu ince tel, son geri çekmede temizce kopmaya hazır hale gelir.
- Çok hızlı çekilirse ince tel düzgün oluşmaz; fazla yavaş olursa uzayan plastik besleyicide takılma riski doğurabilir.

![İlk olarak akıntıyı durdurmak için filament geri çekilir](../../../articles/images/filament_switch_anti_ooze.svg)
![İkinci aşamada kolay kopacak ince bir tel oluşturmak için filament yavaşça geri çekilir ve soğumaya bırakılır](../../../articles/images/filament_switch_break_preparation.svg)
![Üçüncü aşamada filamenti tamamen koparmak için hızlıca biraz daha geri çekilir](../../../articles/images/filament_switch_break.svg)

**Bu ayar Cura arayüzünde görünmez ve dilimleme sırasında kullanılmaz; yalnızca malzeme profillerinde yer alır.** Cura'nın malzeme dosyasını destekleyen yazıcılar, `M600` komutuyla tetiklenen filament değişimlerinde bu hızı kullanır.
