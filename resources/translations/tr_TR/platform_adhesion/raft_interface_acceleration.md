Alt Taban Orta Katman İvmesi (Raft Middle Print Acceleration)
====
<!--if cura_version<5.0:Bu ayar, alt tabanın (Raft) orta katmanı basılırken yazıcı kafasının hızlanma ivmesini belirler. Alt, orta ve üst katmanların ivmesi ayrı ayrı ayarlanabilir.-->
<!--if cura_version>=5.0-->Bu ayar, alt tabanın (Raft) orta katmanları basılırken yazıcı kafasının hızlanma ivmesini belirler. Alt, orta ve üst katmanların ivmesi ayrı ayrı ayarlanabilir.<!--endif-->

![Alt tabandaki orta katmanların yeri](../../../articles/images/raft_dimensions_simplified.svg)

* **İvmeyi artırınca:** Alt taban genelde uzun düz çizgilerden oluştuğu için baskı süresini neredeyse hiç kısaltmaz; sadece çizgi sonundaki dönüşlerde ufak bir zaman kazandırır.
* **Titreşim ve kopma riski:** İvmeyi yükseltmek orta <!--if cura_version<5.0:katman--><!--if cura_version>=5.0-->katmanlar<!--endif--> basılırken yazıcıyı daha fazla sarsar; bu da alt tabanın tabladan kopma riskini hafifçe artırır.
