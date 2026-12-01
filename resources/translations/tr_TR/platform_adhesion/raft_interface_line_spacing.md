Alt Taban Orta Katman Çizgi Aralığı (Raft Middle Spacing)
====
Bu ayar, alt tabanın (Raft) orta <!--if cura_version<5.0:katmanındaki--><!--if cura_version>=5.0-->katmanlarındaki<!--endif--> yan yana çizgiler arasındaki boşluğu belirler. Tıpkı [İç Dolgu Çizgi Mesafesi](../infill/infill_line_distance.md) gibi çalışır; alt tabanın sertliğini ve üst katmanları ne kadar iyi taşıyacağını ayarlar.

![Alt taban ölçülerini gösteren şema](../../../articles/images/raft_dimensions.svg)

* **Aralığı artırınca:** Alt taban daha hızlı basılır. Ayrıca daha esnek hale geldiği için baskı bitince parçadan kırıp ayırmak kolaylaşır.
* **Çok açınca (Riski):** Çizgiler birbirinden fazla uzaklaşırsa üst katmanlar alttan iyi desteklenemez ve yüzey dalgalı çıkar. Bu da hem modelin alt tabana tutunmasını bozar hem de parçanın alt yüzeyini çirkinleştirir.
