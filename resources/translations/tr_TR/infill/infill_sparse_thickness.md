İç Dolgu Katman Kalınlığı (Infill Layer Thickness)
====
İç dolgu dışarıdan görünmediği için katman kalınlığını artırıp baskı süresini kısaltmanı sağlar. Üst üste gelen iç dolgu katmanlarını birleştirir; yani bazı katmanlarda hiç iç dolgu basmaz, en üstteki birleşik katmanda ise aradaki boşluğu kapatacak kadar daha fazla filament akıtır.

Katman önizlemesinde iç dolgu çizgileri çok kalınlaşmış gibi görünür. Gerçek baskıda ise plastik yana yayılmak yerine biraz daha aşağı doğru sarkar.

![Katman yüksekliğinin üç katına ayarlanmış iç dolgu katman kalınlığı](../../../articles/images/infill_sparse_thickness.png)

Bu değer normal katman yüksekliğinin tam katı olmalıdır; değilse Cura en yakın kata otomatik yuvarlar.

* **Çok yükseltmeye dikkat:** Dış duvardan iç dolguya geçerken nozuldaki filament akışının aniden hızlanıp yavaşlaması gerekir. Akış bu değişime hemen yetişemediği için iç dolgunun başında eksik, bitişinden hemen sonra ise fazla plastik basabilir.
* **Eğimli duvarlara dikkat:** Altında veya üstünde başka iç dolgu olmayan ara katmanlarda normal katman kalınlığıyla basmaya devam eder. Bu da eğimli duvarların hemen yanında ufak iç dolgu çizgileri çıkmasına yol açabilir.
