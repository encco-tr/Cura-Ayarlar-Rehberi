Akış Hızı Telafi Çarpanı (Flow Rate Compensation Factor)
====
Bu deneysel ayar, Marlin yazılımındaki [Linear Advance](http://marlinfw.org/docs/features/lin_advance.html) özelliğine benzer şekilde çalışır; yazıcı bir çizgiden diğerine geçerken filament akış hızı değiştiğinde oluşabilecek eksik veya fazla plastik basma sorunlarını dengeleme şiddetini ayarlar.

Yazıcı her yeni hareket öncesinde bir sonraki çizginin ihtiyacına göre nozul içindeki basıncı önceden hazırlar:
* **Akış hızı aynıysa:** Çizgi kalınlığı, katman yüksekliği ve hız değişmediyse filament ekstra ileri veya geri oynatılmaz.
* **Akış hızı artacaksa:** Nozul içindeki basıncı yükseltmek için filament bir miktar ileri itilir, böylece yeni çizgide plastik eksik kalmaz.
* **Akış hızı düşecekse:** Fazla plastik kusmasını önlemek için filament biraz geri çekilir ve nozul basıncı düşürülür.

Bu çarpan ayarıyla oynadığında baskıda şunlar değişir:
* **Artırınca:** Akış telafisi daha güçlü uygulanır, eksik/fazla plastik hataları azalır ve parça ölçüleri daha tutarlı çıkar. Ancak filament motoru çok daha fazla ileri-geri hareket ettiği için baskı süresi uzar.
* **Azaltınca:** Telafi etkisi yumuşar, baskı süresi üzerindeki ek yük azalır.
* **Riski (Neden deneysel?):** Telafi işlemi tek bir çizginin uzunluğu boyunca yapılır. Çizgi çok kısaysa filamentin çok hızlı hareket etmesi gerekir; ekstruder yetişemediği için yazıcı kafası yavaşlar ve o noktada plastik topaklanması (kabarcık) oluşabilir. Çizgi çok uzunsa da telafi etkisi zayıflar. Bu kararsızlık yüzünden ayar hâlâ deneysel aşamadadır.
