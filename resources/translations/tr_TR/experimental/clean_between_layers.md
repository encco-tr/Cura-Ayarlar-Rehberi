Katmanlar Arasında Nozulu Silme (Wipe Nozzle Between Layers)
====
Yazıcında dahili bir nozul temizleme fırçası varsa, her katmanın sonunda nozul ucunda biriken plastik artıklarını fırçaya sürterek temizleyen işlemi açar.

![Katman sonunda nozul silme hareketlerinin şeması](../../../articles/images/clean_between_layers.svg)

Silme işlemi şu sırayla çalışır:
1. [Geri çekme açıksa](wipe_retraction_enable.md) filament geri çekilir.
2. [Z sıçraması açıksa](wipe_hop_enable.md) nozul yukarı kalkar veya tabla aşağı iner.
3. Nozul, [fırça konumunun](wipe_brush_pos_x.md) ötesine hareket eder.
4. Nozul, fırça üzerinde [belirlenen tekrar sayısı kadar](wipe_repeat_count.md) silinir.
5. Nozul eski konumuna geri döner.
6. Açıksa Z sıçraması kapatılır ve filament tekrar ileri itilir.
7. Baskı [belirli bir süre](wipe_pause.md) bekledikten sonra devam eder.

* **Ne işe yarar?** Yüzey gerilimi yüksek olup nozul dışına tırmanarak kafada biriken filamentlerin ya da elyaf/dolgu katkılı filamentlerin nozul ucunda bıraktığı pisliklerin baskıyı bozmasını ve parçaya bulaşmasını engeller.
* **Kısıtlama:** Şu an için çok esnek değildir; her zaman baskının son kaldığı Y koordinatında kalarak yalnızca X ekseni boyunca silme yapar. Yani köşeye yerleştirilmiş küçük bir fırçayla düzgün çalışmaz, fırçanın baskı alanının bir kenarı boyunca uzanması gerekir.
