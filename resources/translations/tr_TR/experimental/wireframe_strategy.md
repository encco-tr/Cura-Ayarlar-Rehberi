Kafes Baskı Stratejisi (WP Strategy)
====
Kafes baskıda (Wire Printing) en kritik nokta, katmanları birbirine bağlayan ek yerlerinin sağlam tutunmasıdır. Bu ayar, bu bağlantı noktalarını güçlendirmek için yazıcının hangi yöntemi uygulayacağını seçmeni sağlar.

Telafi Et (Compensate)
----
Bu seçenekte yazıcı, plastiğin sarkma ve sürüklenme huyunu önceden telafi etmeye çalışır. Nozuldan çıkan sıcak plastik donana kadar biraz aşağı çöker ve nozul hareket ettikçe peşinden sürüklenir. Bu yöntem, testere dişi deseni bilerek ters yönde esneterek plastiğin sonunda tam olması gereken noktaya oturmasını hedefler.

Bunun için iki farklı telafi ayarı vardır: sadece dikey çökme için [sarkma telafisi](wireframe_fall_down.md) ve plastiğin nozulla sürüklenmesini düzeltmek için çapraz yönde [sürüklenme telafisi](wireframe_drag_along.md).

Düğüm At (Knot)
----
Bu seçenek aktifken, her testere dişinin tepesinde küçük bir yukarı ve geri hareketi yapılarak orada bir plastik "düğümü" oluşturulur. Amaç, üzerine gelecek yatay halkanın tutunabileceği daha geniş bir alan yaratmaktır. Düğüm sağa sola hafifçe taştığı için üstteki halka milimetrik denk gelmese bile yakalama şansı artar. Ayrıca yukarı doğru azıcık uzadığı için yatay halka üstüne bastırılarak oturur ve bu boşta hareket sırasında geri çekme yapılmadığından sızan plastik ekstra bir tutunma damlası oluşturur.

![Düğümün nerede atıldığı ve boyutunun nasıl hesaplandığı](../../../articles/images/wireframe_top_jump.svg)

Bu düğüm hareketi 3 adımda yapılır:
1. Nozul önce hafifçe yukarı ve geriye doğru hareket eder.
2. Eğer [tepe beklemesi](wireframe_top_delay.md) ayarlıysa, düğümün en uç noktasında ayarlanan süre kadar duraklar.
3. Son olarak nozul normal yüksekliğine geri inerken aynı anda ileri ve dikey çizgiden uzağa doğru hareket eder.

Geri Çek (Retract)
----
Bu yöntemde testere dişi desen basılırken her yukarı çıkışın ardından filament geri çekilir. Amaç plastik ipi kopararak önceki çizginin nozulun peşinden sürüklenmesini engellemektir. Sonrasında nozul 1 mm yukarı zıplayıp alt katmana doğru çapraz inişine geçer.

* **Dezavantajları:** Çapraz iniş çizgisinde de plastik akışı kopuk olduğu için o kısımda basılan filament alt katmanda sadece bir topak olarak kalır ve işe yaramaz. Ayrıca arada neredeyse hiç filament basmadan sürekli geri çekme yapıldığı için itici dişli filamenti aşındırabilir ve baskı süresi çok uzar.
