Tel Kafes Akış Oranı (WP Flow)
====
Tel Kafes Baskı (Wire Printing) modunda plastik akış miktarını ayarlar. Çizgi genişliği ve katman yüksekliği üzerine çarpan olarak çalışır ve bu baskı tekniğinde toplamda ne kadar filament basılacağını doğrudan kontrol eder.

Bu ayar tüm tel kafes baskının akışını değiştirir; istersen [yatay halkalar](wireframe_flow_flat.md) ile [dikey ve çapraz bağlantılar](wireframe_flow_connection.md) için akışı ayrı ayrı da ayarlayabilirsin. Tel Kafes Baskı çizgi ve katman aralıklarını çizgi genişliğine veya katman yüksekliğine göre değil, yalnızca [bağlantı yüksekliği](wireframe_height.md) ve [tavan içe çekme mesafesi](wireframe_roof_inset.md) ayarlarına göre hesaplar. Aslında [Katman Yüksekliği](../resolution/layer_height.md), [Çizgi Genişliği](../resolution/line_width.md) veya normal [Akış](../material/material_flow.md) ayarlarıyla da aynı etkiyi alabilirsin; ancak bu ayrı ayar sayesinde normal baskı profillerini bozmadan sadece Tel Kafes baskılar için ideal akışı kaydedebilirsin.

* **Artırırsan:** Teller kalınlaşır; plastik soğuyup sertleştiğinde kafes yapı çok daha tok ve sağlam olur. Ancak kalın plastik daha geç soğuduğu için teller aşağı sarkabilir ve bağlantı noktaları tam tutmayarak baskıyı bozabilir.
* **Azaltırsan:** Teller incelir ve havada çok daha hızlı donar, sarkma azalır. Fakat fazla düşürürsen kafes zayıflar ve kolay kırılır.
