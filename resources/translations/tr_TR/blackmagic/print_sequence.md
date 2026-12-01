Baskı Sırası (Print Sequence)
====
Tablaya birden fazla parça dizdiğinizde, yazıcının bu parçaları aynı anda katman katman mı yoksa tek tek sırayla mı basacağını seçer. İki seçeneğiniz vardır.

Hepsi Aynı Anda (All at Once)
----
Yazıcı tüm parçaların birinci katmanını basar, sonra hepsinin ikinci katmanına geçer; yani bütün parçalar aşağıdan yukarı aynı anda yükselir.

* Küçük parçalar basarken bir sonraki katmana geçene kadar önceki katman soğumaya daha çok vakit bulur, böylece baskı kalitesi artar.
* Tablanın tüm baskı alanını sonuna kadar kullanabilirsiniz.

Tek Tek Sırayla (One at a Time)
----
Yazıcı önce bir parçayı en başından en sonuna kadar tamamen bitirir, ardından nozulu tablaya indirip sıradaki parçayı basmaya geçer.

* Baskı sırasında elektrik kesilirse veya bir sorun çıkarsa, o ana kadar tamamlanmış olan parçalar sapasağlam elinizde kalır.
* Kafa sürekli parçalar arasında gidip gelmediği için baskı süresi kısalır, ayrıca nozulun parçaya girip çıktığı yerlerdeki izler azalır.

Ancak kafa veya taşıyıcı milin basılmış parçalara çarpmaması için bu modda bazı kısıtlamalar vardır:
* Yazıcınızın makine ayarlarındaki köprü yüksekliğinden (nozul ucuyla kafayı taşıyan mil arasındaki dikey mesafe) daha uzun parçalar basamazsınız. Kafa ikinci parçayı basmak için tablaya indiğinde, taşıyıcı mil ilk bastığınız uzun parçaya çarpabilir. (Teoride en son basılan parça yüksek olabilir ama Cura işi garantiye almak için buna izin vermez.)
* Kafanın yanlardaki bitmiş parçalara sürtmemesi için parçalar arasında normalden daha fazla boşluk bırakmanız gerekir.
* Parçaların basılma sırası, birbirine en yakın şekilde dizilebilmeleri için otomatik olarak ayarlanır; özellikle asimetrik baskı kafalarında bu tablada epey yer kazandırır.

**Tek Tek Sırayla modu sadece tek nozullu baskılarda açılır. Çift veya çoklu ekstrüderli bir yazıcı kullanıyorsanız, bu ayarın görünmesi için diğer ekstrüderleri kapatmalısınız.**
