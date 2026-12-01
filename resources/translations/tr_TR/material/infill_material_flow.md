İç Dolgu Akış Oranı (Infill Flow)
====
Baskının geri kalanındaki akışı değiştirmeden yalnızca iç dolgunun filament akışı oranını ayrı olarak ayarlamanızı sağlar.

- **Ne işe yarar?** İç dolgudaki filament akışı veya sağlamlık sorunlarını hızlıca toparlamak için pratik ama geçici bir çözümdür. Aynı etki [iç dolgu çizgi mesafesi](../infill/infill_line_distance.md) ve [iç dolgu çizgi genişliği](../resolution/infill_line_width.md) ile de alınabilir, fakat akış yüzdesini değiştirmek çoğu zaman daha kolay anlaşılır.
- **Daha kalıcı çözümler:** İç dolgudaki akış ve dayanım sorunları genelde ya desen çizgilerinin birbiriyle kesişmesinden ya da iç dolgu ile diğer bölgeler arasındaki akış hızı farkının çok açılmasından kaynaklanır. Akışı artırmak yerine şunları denemek daha iyi sonuç verir:
  - Zikzak gibi kendi üzerinden geçmeyen bir [iç dolgu deseni](../infill/infill_pattern.md) seçin.
  - [İç dolgu çizgi genişliğini](../resolution/infill_line_width.md), dış duvarlar ile üst ve alt yüzeylerin akış hızına yakın bir değere ayarlayın.
  - Sağlamlık için çizgi genişliğini artırmanız gerekiyor ama akış hızı sınırına takılıyorsanız, akışı yükseltmek yerine [iç dolgu çarpanını](../infill/infill_multiplier.md) kullanın.
