Spiral Basma / Vazo Modu (Spiralize Outer Contour)
====
Bu ayar, parçayı katman katman duraksamadan, tek bir kesintisiz spiral çizgi halinde yukarı doğru basarak dikiş izini tamamen yok etmeye yarar. Vazo ve abajur gibi içi boş modellerde kullanıldığı için piyasada "Vazo Modu" diye bilinir.

Normal baskıda nozul her katman bitiminde bir üste çıkarken anlık duraksar ve yüzeyde [katman birleşim izi (dikiş izi)](../troubleshooting/seam.md) bırakır. Spiral mod açıldığında Cura iç dolguyu ve üst yüzeyi tamamen iptal eder; sadece alt tabanı ve tek sıra dış duvarı basar. Yanına [Spiral Dış Çizgiyi Yumuşat (Smooth Spiralized Contours)](smooth_spiralized_contours.md) ayarını da açarsan, nozul bir tur dönerken Z ekseni yavaş yavaş yükselir; böylece katman geçişi hiç olmadan kusursuz bir spiral elde edersin.

Bu modu açınca baskıda neler değişir?
* **Çok hızlı basar:** İç dolgu ve üst yüzey olmadığı, kafa sürekli hareket ettiği için baskı süresi ciddi oranda kısalır.
* **Yüzey cam gibi pürüzsüz olur:** [Spiral Dış Çizgiyi Yumuşat](smooth_spiralized_contours.md) açıksa katman geçişi yaşanmaz, dolayısıyla parçada hiç [katman birleşim izi (dikiş izi)](../troubleshooting/seam.md) kalmaz.
* **Parça kırılgan olur:** Tek duvar basıldığı için parça sağlam olmaz. Özellikle büyük modellerde ince duvar nedeniyle [katman ayrılması](../troubleshooting/layer_splitting.md) riski artar.
* **Su sızdırmazlık zordur:** Dikiş izinin olmaması su tutmaya yardımcı olsa da büyük parçalarda tek duvar su sızdırabilir. Sızdırmazlık için genelde en az 2 duvar gerekir, ancak spiral modda ikinci duvar basılamaz.

**Dikkat:** Yatay çıkıntıları çok olan modellerde spiral mod işe yaramaz. Üst yüzey basmadığı ve havada kalan eğimlerle (sarkmalarla) baş edemediği için düz yatay kısımlar havada çöker. Ayrıca aynı katmanda birden fazla ayrı parça varsa düzgün çalışmaz.
