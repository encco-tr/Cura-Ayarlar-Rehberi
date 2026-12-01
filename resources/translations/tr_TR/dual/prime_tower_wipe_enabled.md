Bekleyen Nozulu Temizleme Kulesinde Sıyır (Wipe Inactive Nozzle on Prime Tower)
====
Bu ayar açıldığında yazıcı, yeni nozulu temizleme kulesinde hazırladıktan hemen sonra bir önceki aktif nozulun ucunu da kulenin ortasına sürterek temizler. Böylece bekleme moduna geçen sıcak nozulun ucundan sızan kalıntılar baskının yan duvarlarına bulaşmaz.

Ayar açıkken işlemler şu sırayla ilerler:
1. Yazıcı yeni ekstrudere geçer.
2. Yeni ekstruder temizleme kulesine filament basarak akışı hazırlar (bu sırada az önce devreden çıkan eski nozul biraz soğuyup sızdırmayı yavaşlatır).
3. Önceki nozulun ucu temizleme kulesinin ortasından geçirilerek ucundaki sızıntı sıyrılır.
4. Yazıcı yeni ekstruderle parçayı basmaya devam eder.

Dikkat edilmesi gereken nokta:
- **Önizlemedeki garip kafa hareketi:** Nozulları arasında fiziksel mesafe bulunan çift nozullu yazıcılarda, katman önizlemesini izlerken kulenin biraz uzağına yapılan boş bir hareket görebilirsin. Bu hatalı bir hareket değildir; aktif nozul kenara kayarken, az önce işi biten diğer nozulu temizleme kulesinin üzerine denk getirmek için yapılır (bekleyen nozul önizlemede görünmediği için hareket boşuna gibi görünür).
