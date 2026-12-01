Koparma Geri Çekme Hızı (Break Retraction Speed)
====
Filament değişimi sırasında filamenti nozul içindeki erimiş plastikten koparmak için yapılan son geri çekme hareketinin hızını belirler.

Bu son hız hamlesi şöyle çalışır:
- İlk iki aşamada incecik uzatılıp soğutulan uç, bu aşamada hızlıca geri çekilerek bir anda koparılır.
- Hız düşük kalırsa erimiş kalıntıdan temizce kopmak yerine yeniden sünüp ince bir ip oluşturabilir ve besleyicide sıkışmaya yol açabilir.

![İlk olarak akıntıyı durdurmak için filament geri çekilir](../../../articles/images/filament_switch_anti_ooze.svg)
![İkinci aşamada kolay kopacak ince bir tel oluşturmak için filament yavaşça geri çekilir ve soğumaya bırakılır](../../../articles/images/filament_switch_break_preparation.svg)
![Üçüncü aşamada filamenti tamamen koparmak için hızlıca biraz daha geri çekilir](../../../articles/images/filament_switch_break.svg)

**Bu ayar Cura arayüzünde görünmez ve dilimleme sırasında kullanılmaz; yalnızca malzeme profillerinde tanımlanır.** Malzeme dosyası formatını anlayan yazıcılar, `M600` komutuyla tetiklenen filament değişimlerinde bu hız değerini uygular.
