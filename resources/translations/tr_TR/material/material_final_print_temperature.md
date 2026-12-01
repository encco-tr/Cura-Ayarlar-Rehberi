Son Baskı Sıcaklığı (Final Printing Temperature)
====
Çift nozullu yazıcılarda diğer nozula geçmeden hemen önce, aktif nozulun önceden hafifçe soğutularak indirileceği sıcaklığı belirler.

Bu ayarı kullandığınızda süreç şöyle işler:
- Cura, nozul değişimi tam gerçekleştiği anda nozulun bu sıcaklığa inmiş olmasını hesaplayarak soğutmayı son katman/hareket bitmeden biraz önce başlatır.
- Geçiş anından sonra nozul bekleme sıcaklığına (stand-by) doğru soğumaya devam eder.
- Bu değeri normal baskı sıcaklığından biraz düşük tutarsanız, diğer nozul baskı yaparken bekleyen nozulun ucundan sızdırma (akıntı) yapma riski azalır; aşırı düşürürseniz geçişten hemen önceki son çizgilerde plastik akışı zorlaşabilir.

![Soğutmanın ne zaman başlayacağı (ön soğutma), nozul değişimi anında Son Baskı Sıcaklığına ulaşacak şekilde hesaplanır](../../../articles/images/temperature_regulation.svg)
