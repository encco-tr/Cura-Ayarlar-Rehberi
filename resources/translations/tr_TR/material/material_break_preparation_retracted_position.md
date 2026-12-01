Koparma Hazırlığı Geri Çekme Konumu (Break Preparation Retracted Position)
====
Filament değişimi sırasında eski filamentin besleyiciye takılmadan temizce koparılabilmesi için ikinci aşamada filamentin ne kadar geri çekileceğini belirler.

Bu süreç pratikte şöyle işler:
- İlk geri çekmeyle akış durdurulduktan sonra filament yavaşça bu konuma çekilerek ucunda ince bir tel uzatılır.
- Isıtma bölgesinden dışarı çıkan bu ince kısım hızla soğuyup sertleşir.
- Bir sonraki hızlı geri çekme aşamasında bu sertleşmiş ince uç kolayca ve temiz şekilde kopar.

![İlk olarak akıntıyı durdurmak için filament geri çekilir](../../../articles/images/filament_switch_anti_ooze.svg)
![İkinci aşamada kolay kopacak ince bir tel oluşturmak için filament yavaşça geri çekilir ve soğumaya bırakılır](../../../articles/images/filament_switch_break_preparation.svg)
![Üçüncü aşamada filamenti tamamen koparmak için hızlıca biraz daha geri çekilir](../../../articles/images/filament_switch_break.svg)

**Bu ayar Cura arayüzünde görünmez ve dilimleme sırasında kullanılmaz; yalnızca malzeme profillerinde tanımlanır.** Cura'nın malzeme dosya formatını tanıyan yazıcılar, örneğin son işleme (post-processing) betiğiyle G-code'a `M600` komutu eklendiğinde filament değişim sürecini bu değere göre yönetir.
