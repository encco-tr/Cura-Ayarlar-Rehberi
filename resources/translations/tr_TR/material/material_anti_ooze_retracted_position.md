Akıntı Önleyici Geri Çekme Konumu (Anti-ooze Retracted Position)
====
Bazı yazıcılarda filament değişimi sırasında filamentin besleyici içinde takılmadan çıkabilmesi için ucunun temizce koparılması gerekir. Bu ayar, o koparma işleminin ilk adımında filamentin ne kadar geri çekileceğini belirler.

- Nozul haznesindeki basıncı hızla düşürüp filament sızmasını durdurmak için filamentin ilk etapta geri çekileceği konumu ayarlar.
- Bu adımda filament henüz koparılmaz; amaç sadece akıntıyı kesmektir.

![İlk olarak bu ayara göre sızmayı durdurmak için filament geri çekilir](../../../articles/images/filament_switch_anti_ooze.svg)
![İkinci olarak kolay kopacak ince bir tel çekmek ve sertleşmesini beklemek için filament yavaşça geri çekilir](../../../articles/images/filament_switch_break_preparation.svg)
![Üçüncü olarak filamenti koparmak için hızlıca biraz daha geri çekilir](../../../articles/images/filament_switch_break.svg)

**Bu ayar şu anda Cura arayüzünde hiçbir zaman görünmez; yalnızca profiller üzerinden tanımlanabilir ve Cura dilimleme sırasında bunu kullanmaz. Ancak Cura'nın malzeme dosyası formatını tanıyan yazıcılar filament değiştirme adımlarını doğru ayarlamak için bu veriden yararlanabilir.** Sonradan düzenleme (post-processing) betiğiyle baskıya `M600` komutu eklenerek filament değişimi tetiklenebilir.
