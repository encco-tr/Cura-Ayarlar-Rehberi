Ekstra İç Dolgu Duvarı Sayısı (Extra Infill Wall Count)
====
İç dolgu alanlarının etrafına ekstra duvar sırası ekler. Genel [duvar sayısını](../shell/wall_line_count.md) artırmaya benzer ama bu duvarlar üst ve alt yüzeyin dışını sarmaz; doğrudan iç dolgunun kendi çevresine ve üst/alt yüzeyle iç dolgu arasına eklenir.

Bu duvarlar iç dolgu ayarlarıyla basılır.

![İç dolgunun etrafında iki ekstra duvar sırası](../../../articles/images/infill_wall_line_count.png)

[Ekstra yüzey duvarı](../top_bottom/skin_outline_count.md) eklemeye kıyasla farkları şunlardır:
* **Sağlamlık ve görünüm:** Parçayı ciddi ölçüde sağlamlaştırır ve iç dolgu izinin dışarıdan belli olmasını azaltır.
* **Süre ve maliyet:** Baskı süresini ve harcanan filamenti artırır. Yüzey duvarları zaten basılacak yüzey alanından yerken, iç dolgu %100 olmadığı sürece bu ayar doğrudan ekstra malzeme ekler.
* **Pratik ipucu:** Üst ve alt yüzey çizgilerinin boşlukta sonlanıp sarkmaması için iç dolgunun ya da yüzeyin etrafına en az 1 ekstra duvar sırası eklemek her zaman iyidir.
