Üst/Alt Yüzey Çizgi Yönleri (Top/Bottom Line Directions)
====
Bu ayar, üst ve alt yüzeydeki çizgilerin hangi açıyla basılacağını belirler. Virgülle ayırarak derece cinsinden birden fazla açı yazabilirsin; yazıcı her katmanda sırayla bu yönlere döner (örneğin `[0, 30, 60]` yazdığında X eksenine göre 0°, 30° ve 60° açılarla ilerler).

![0°, 60° ve 120° açılarla sırayla basılan çizgi deseni](../../../articles/images/skin_angles.gif)

Varsayılan olarak çizgiler iki çapraz yönde basılır. Klasik X-Y eksenli yazıcılarda nozul dönüş yaparken iki motoru birden kullanabildiği için en temiz sonuç genelde bu şekilde alınır. Yine de açıyı değiştirmek şu durumlarda işine yarar:

* **Görünüm:** Yüzeydeki ışık yansımasını ve çizgi yönünü istediğin gibi ayarlayabilirsin.
* **Sağlamlık:** Parça, üst/alt yüzey ve iç dolgu çizgilerine paralel gelen itme-çekme kuvvetlerine karşı daha dirençli olur.
* **Sarkmayı azaltma ve tasarruf:** Parça bir yönde çok inceyse, çizgileri o dar boşluğu köprüleyecek yönde basmak iç dolgu ihtiyacını azaltır. Ayrıca iç dolguya dik bir açı seçersen yüzey çizgileri dolgunun üzerinden daha sağlam atlar ve üst yüzey daha düzgün çıkar.
* **Delta veya H-köprülü yazıcılarda hassasiyet:** X ve Y yönü için ayrı birer motoru olmayan bu yazıcılarda mekanik yapıya uygun açı seçmek baskı doğruluğunu artırır.
