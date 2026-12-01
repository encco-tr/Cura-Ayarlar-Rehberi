Yarım Kalan Baskı (Unfinished Print)
====
Bazen 3D baskı daha bitmeden yarıda kesilir ve parça yarım kalır. Bunun arkasında donanımsal arızalardan dilimleme ayarlarına kadar birkaç farklı sebep olabilir; bazıları Cura ayarlarıyla kolayca çözülebilir.

![Baskının ortasında filament akışı tamamen durmuş](../../../articles/images/unfinished_print.jpg)

Yazıcı Kaynaklı Sorunlar
----
Baskının yarım kalmasının sebebi bazen doğrudan yazıcının kendisidir. Bu gibi donanım veya yazılım sorunlarına Cura içinden müdahale etmek pek mümkün değildir. En sık karşılaşılan durumlar şunlardır:
* **Elektrik kesintisi:** Cura'nın yapabileceği tek şey baskıyı biraz daha hızlı alıp elektrik gitme ihtimaline yakalanma süresini kısaltmaktır.
* **Güç kaynağı veya ısı arızası:** [Tabla sıcaklığı](../material/material_bed_temperature.md) veya [nozul sıcaklığı](../material/material_print_temperature.md) çok yüksek ayarlanırsa bazı yazıcılarda güç kaynağı aşırı yüklenip kapanabilir ya da sıcaklık sensörü hata verip baskıyı durdurabilir.
* **Yazılım (Firmware) donması:** Yazıcı yazılımındaki bir hata yüzünden makine tepkisiz kalabilir. G-code dosyasında yazıcının tam olarak nerede donduğunu bulabilirseniz (genelde baskı başında veya sonunda olur), buna yol açan başlangıç/bitiş G-code komutlarını düzenlemeniz gerekebilir.
* **Filament makarasının düğümlenmesi:** Filamentin ucu besleyiciye takılı değilken ya da makaranın kenarındaki sabitleme deliğine geçirilmemişken ucunu *asla* serbest bırakmayın. Boşta kalan uç makaraya geri sarılıp diğer turların altına girerse düğüm olur. Makarada yüzlerce metre filament olduğu için baskı ortasında bu düğümü açmak çok zordur ve besleme durur.

Filamentin Sıyırması / Ezilmesi
----
Besleyici dişli (extruder), filamenti itmek için bazen çok fazla güç uygular. Aynı filament parçası sürekli ileri geri itilip çekildiğinde dişli filamenti oyar (sıyırır) ve artık kavrayamaz hale gelir. Bu durumda plastik akışı kesilir ve yazıcı havaya boş hareketler yapmaya devam eder.

![Besleyici dişli tarafından oyulmuş filament](../../../articles/images/grinding.jpg)

Bunun baskı sırasında olup olmadığını anlamak için parmağınızı filamentin besleyiciye girdiği noktaya hafifçe koyup hareketi hissedebilirsiniz; filament hiç ilerlemiyorsa büyük ihtimalle sıyırmıştır. Filamenti çıkarıp ucuna yakın yerde dişli izi ve oyulma olup olmadığına da bakabilirsiniz.

Bu sorunu önlemek için Cura'da şu ayarları yapabilirsiniz:
* [Maksimum Geri Çekme Sayısı](../travel/retraction_count_max.md) değerini düşürün veya [Minimum Akış Mesafesi Penceresi](../travel/retraction_extrusion_window.md) değerini artırın. Böylece belirli bir filament uzunluğu boyunca yapılan geri çekme sayısı sınırlanır ve dişli aynı yeri defalarca ezip durmaz.
* [Geri Çekme Mesafesini](../travel/retraction_amount.md) azaltın. Bu da aynı filament bölgesinin daha az ileri geri gitmesini sağlar.
* [Geri Çekme Hızını](../travel/retraction_speed.md) düşürün. Filament hızlı çekilip itilirken yolda bir tıkanıklık veya dirençle karşılaşırsa dişli filamenti kolayca sıyırır; hızı azaltmak bu riski düşürür.
* [Katman Yüksekliğini](../resolution/layer_height.md), [Çizgi Genişliğini](../resolution/line_width.md) veya [baskı hızlarını](../speed/speed_print.md) düşürerek daha yavaş basın. Bu sayede besleyicinin filamenti itmek için harcadığı güç azalır ve sıyırma ihtimali düşer.
