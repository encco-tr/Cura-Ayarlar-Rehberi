Köşe Dönüş Sertliği Kontrolünü Aç (Enable Jerk Control)
====
Köşe dönüş sertliği (Jerk), nozulun köşelerden geçerken hızını ne kadar koruyabileceğini belirler. Bu ayarı açtığında baskının farklı bölümleri için köşe dönüş sertliğini Cura üzerinden kendin yönetirsin; kapattığında ise kontrolü yazıcının yazılımına (firmware) bırakırsın. Yazıcının kendi değeri genelde yüksek ayarlıdır, çünkü dilimleyicinin kontrol etmesine izin verir.

![Hız, ivme ve köşe dönüş sertliği (Jerk) arasındaki ilişki](../../../articles/images/velocity_acceleration_jerk.svg)

**3D yazıcıdaki "Jerk" kavramı, fizikteki ivme değişimi anlamındaki jerk ile aynı değildir.** Bu terimi Marlin yazılımı ortaya çıkarmıştır. Normalde nozulun yolu eksiksiz takip edebilmesi için her köşede hızını 0 mm/s'ye düşürmesi gerekir; fakat duraksamak her köşede plastik birikmesine ve topaklanmaya yol açar. Bunun yerine Marlin, nozulun köşelerde hızını sıfırlamadan tek seferde yön değiştirmesine izin verir. Köşede hızını kesmeden yapabildiği bu maksimum sıçrama miktarına "Jerk" denir.

Marlin tabanlı olmayan yazılımlar (örneğin Sailfish ailesi) Cura'daki bu ayarı dikkate almaz, yani değiştirsen de bir etkisi olmaz.

Örnek hesaplama
----
Çok basit bir hareket düşünelim: Nozul önce sağa 100 mm, sonra aşağı 100 mm gidecek. Baskı hızı 50 mm/s, ivme 1000 mm/s^2, Jerk ise 10 mm/s olsun:
1. Başlangıçta Marlin, Jerk değerinin yarısını alarak nozulu doğrudan 5 mm/s hızla harekete başlatır.
2. 1000 mm/s^2 ivmeyle 5 mm/s'den 50 mm/s hıza çıkması 0.045 saniye sürer ve bu sürede 1.2375 mm yol alır.
3. Nozul bir süre 50 mm/s sabit hızla sağa doğru ilerler.
4. 90 derecelik köşeye yaklaşırken Marlin hızı hesaplar: Sağa `cos(90/2) * (10/2)` mm/s hızla girip aşağı `cos(90/2) * (10/2)` mm/s hızla çıkması gerekir. Yani köşeyi yaklaşık 7.07 mm/s hızla döner.
5. 50 mm/s'den 7.07 mm/s hıza yavaşlaması 0.043 saniye sürer.
6. `[7.07, 0]` ve `[0, 7.07]` hız vektörleri arasındaki fark tam olarak 10 mm/s olduğu için nozul köşeyi beklemeden anında döner.
7. Dönüşten sonra 7.07 mm/s'den tekrar 50 mm/s'ye hızlanması 0.043 saniye sürer.
8. Nozul yine 50 mm/s sabit hızla aşağı doğru devam eder.
9. Hareketin sonunda ise 0.05 saniye içinde 50 mm/s'den 0 mm/s'ye yavaşlayıp durur.
