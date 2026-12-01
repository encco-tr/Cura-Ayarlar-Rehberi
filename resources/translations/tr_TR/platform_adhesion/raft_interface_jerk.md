Alt Taban Orta Katman Köşe Dönüş Sertliği (Raft Middle Print Jerk)
====
<!--if cura_version<5.0:Bu ayar, alt tabanın (Raft) orta katmanı basılırken nozulun köşelerden ne kadar sert döneceğini ayarlar. Orta katmanın köşe dönüş sertliği (Jerk), alt ve üst katmanlardan ayrı olarak belirlenebilir.-->
<!--if cura_version>=5.0-->Bu ayar, alt tabanın (Raft) orta katmanları basılırken nozulun köşelerden ne kadar sert döneceğini ayarlar. Orta katmanların köşe dönüş sertliği (Jerk), alt ve üst katmanlardan ayrı olarak belirlenebilir.<!--endif-->

![Alt tabandaki orta katmanların yeri](../../../articles/images/raft_dimensions_simplified.svg)

* **Değeri artırınca:** Alt taban çoğunlukla uzun düz çizgilerden oluştuğu için toplam baskı süresini pek değiştirmez; sadece çizgi sonlarındaki dönüşlerde biraz zaman kazandırır.
* **Titreşim riski:** Köşe dönüş sertliğini (Jerk) artırmak orta <!--if cura_version<5.0:katman--><!--if cura_version>=5.0-->katmanlar<!--endif--> basılırken yazıcıyı daha fazla titretir ve alt tabanı tabladan koparma riskini bir miktar yükseltir.
