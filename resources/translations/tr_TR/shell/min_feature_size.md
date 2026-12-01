En Küçük Detay Boyutu (Minimum Feature Size)
====
Bu ayar, modelde basılacak en ince detayın genişlik sınırını belirler. Burada girdiğin değerden daha ince kalan çıkıntılar ve detaylar hiç basılmaz, Cura tarafından atlanır.

Nozul çapından küçük detayları temiz basmak yazıcının fiziksel sınırları gereği zordur. Yine de Cura bu ince yerleri basmayı deneyebilir; bunun karşılığında ya filament akışı çok zayıf kalır ya da detaylar modelde çizilenden daha kalın çıkar.

Bu ayarı **azaltırsan**:
* Yazıcı modeldeki çok daha ufak ve ince detayları basmaya çalışır.
* [En Küçük İnce Duvar Çizgi Genişliği (Minimum Thin Wall Line Width)](min_bead_width.md) ayarına bağlı olarak bu minik detaylarda ya çok az plastik basılır (bu da [eksik akışa](../troubleshooting/underextrusion.md) yol açabilir) ya da daha normal bir çizgi kalınlığı kullanılıp detaylar olması gerekenden kalın basılır.
* Değeri `0` yaparsan nozul her keskin köşenin en sivri ucuna kadar girer.

Bu ayarı **artırırsan**:
* Zaten düzgün çıkmayacak kadar küçük detaylarla yazıcı hiç uğraşmaz.
* Baskı süresi biraz kısalır ve parça yüzeyi genelde daha derli toplu, temiz çıkar.
