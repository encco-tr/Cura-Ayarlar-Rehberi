Minimum Duvar Akışı (Minimum Wall Flow)
====
Duvar çizgileri üst üste bindiğinde Cura fazla plastiği önlemek için bazı çizgilerin filament akışını kısar; akış çok düştüğünde (örneğin %1'e indiğinde) nozul düz bir çizgi basmak yerine kesik kesik damlacıklar bırakır. Bu ayar, akışı belirlediğiniz oranın altına düşen ince duvar çizgilerini iptal edip boş hareket (travel) olarak geçirir.

![Duvar çakışmaları normal şekilde azaltılmış](../../../articles/images/wall_min_flow_0.png)
![Akışı %50'nin altındaki duvarlar boş harekete çevrilmiş](../../../articles/images/wall_min_flow_50.png)

Nozul bu iptal edilen duvarın yolunu izlemeye devam eder; böylece içinden hafifçe sızan plastik varsa bile doğru yere düşer.

Bu ayarı artırdığınızda veya düşürdüğünüzde şunlar olur:
* **Artırırsanız:** Çok ince basılacak duvarlar tamamen atlanır. Teknik olarak duvarlar biraz ince kalır ama çirkin, boncuk boncuk duran çizgiler yerine daha pürüzsüz bir yüzey elde edersiniz.
* **Azaltırsanız:** İnce çizgileri basmaya çalışır; nozulunuz çok düşük akışta düzgün basamıyorsa yüzeyde pütür ve damlacık izleri oluşabilir.
* **İdeal değer:** Çoğu yazıcı için nozulun damlacık yapmadan basabildiği sınır olan **%60** civarı idealdir. Daha kalın katman yüksekliği veya geniş çizgi kullanıyorsanız, ölçü doğruluğunu korumak için bu değeri biraz daha düşürebilirsiniz.
