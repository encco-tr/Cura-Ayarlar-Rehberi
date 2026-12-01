Alt Taban Üst Katman Sayısı (Raft Top Layers)
====
<!--if cura_version<5.0:Alt tabanın (Raft) en üst kısmında kaç katman basılacağını ayarlar. Her zaman bir taban ve bir orta katman bulunur; bunların üzerine ise istediğin sayıda üst katman eklenir. Bu üst katmanlar, modelin düzgün bir zemine oturması için genelde çok sık basılır.-->
<!--if cura_version>=5.0-->Alt tabanın (Raft) en üst kısmında kaç katman basılacağını ayarlar. Her zaman bir taban katmanı bulunur; [orta katman](raft_interface_layers.md) ve üst katman sayısı ise isteğe göre ayarlanabilir. Bu üst katmanlar, modelin düzgün bir zemine oturması için genelde çok sık basılır.<!--endif-->

![Alt taban üst katmanlarının konumu](../../../articles/images/raft_dimensions_simplified.svg)

* **Katman sayısını artırınca:** Seyrek basılan alt ve orta katmanların üzerinin düzgünce kapatılması (köprülenmesi) kolaylaşır. Yüzey daha pürüzsüz olduğu için hem modelinin alt kısmı daha güzel görünür hem de model alt tabana daha sağlam tutunur.
* **Dikkat edilmesi gereken:** Üst katman sayısını artırmak baskı süresini ciddi şekilde uzatır.
