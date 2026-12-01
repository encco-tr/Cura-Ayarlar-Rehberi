Katman Kayması (Layer Shift)
====
Katman kayması, baskı katmanlarının tam üst üste binmeyip bir noktadan sonra yana kayması sorunudur. Baskı kafası bir sebeple yerinden saparsa, yazıcı kaldığı yerden kayık koordinatlarla basmaya devam eder ve parçanın üst kısmı alt kısmına göre kaymış görünür.

![Bir engele takılma sonucu oluşan tek seferlik katman kayması](../../../articles/images/layer_shift_single.jpg)

Nedenleri
----
Katman kayması genelde iki farklı şekilde karşımıza çıkar:

İlki, baskı kafasının hareket ederken bir engele takılmasıdır. Bu durumda baskının ortasında tek bir noktada belirgin bir kayma olur. Örneğin baskı sırasında yazıcı çerçevesinin içine bir şey bırakırsan ya da [tek tek baskı modunda (One at a Time)](../blackmagic/print_sequence.md) nozul diğer parçaya çarparsa kafa ilerleyemez ve motorlar adım kaçırır. Yazıcı adım kaçırdığını anlayamadığı için hareketi tamamlanmış sanıp sonraki katmanları kaymış hâlde basmaya devam eder.

İkinci tür kayma ise baskının kendisinin mekanik sisteme fazla yük bindirip step motorlara adım kaçırtmasıyla olur. Motor her adım kaçırdığında baskı o noktadan itibaren kayar. Genelde keskin köşelerde her katmanda aynı yerde adım kaçırıldığı için parçanın tamamı veya bir bölümü merdiven gibi yana doğru yamuk çıkar.

Nasıl Önlenir?
----
İlk türdeki çarpmaya bağlı kaymalar genelde Cura ayarlarından değil, fiziksel engellerden kaynaklanır. Cura'da yazıcının baskı alanı doğru girilmişse, kafa sınırların dışına çıkacak G-code üretmez. Eğer buna rağmen dışarı taşan bir hareket varsa, yazıcı yönetimindeki Makine Ayarları (Machine Settings) penceresinden baskı alanı ölçülerini düzeltebilirsin. Bunun dışında baskı kafasının veya hareketli parçaların çarpabileceği hiçbir engel olmadığından emin ol; kabloların yola çıkmadığını ve kafanın her köşeye rahatça uzanacak kadar serbest kaldığını kontrol et. Ayrıca anakart üzerindeki motor sürücülerinin (stepper driver) aşırı ısınıp anlık olarak durmadığından da emin olmalısın.

Baskı boyunca sürekli tekrarlayan kaymalarda ise sorun genellikle hareket sistemine binen aşırı kuvvettir. Bunu çözmek için önce donanımı, ardından Cura ayarlarını gözden geçirebilirsin:

Önce donanımı kontrol et: Kayışlar yeterince gergin mi? Gevşekse gergi vidalarından veya ayarlanabilir motor yuvasından kayışları sık. Kasnakların (pulley) mil üzerinde kayıp kaymadığına bakıp setskur vidalarını sağlamlaştır. Sık görülen bir diğer sorun da elektrik tarafındadır; motorlara keskin dönüşleri yapacak kadar akım gitmiyorsa güç kaynağının ve sürücü akım ayarlarının yeterli olup olmadığını kontrol et.

Donanımda sorun yoksa, Cura'dan yazıcıyı biraz rahatlatabilirsin:
* [Köşe dönüş sertliğini (Jerk)](../speed/jerk_print.md) düşür. Böylece baskı kafası köşelere sert girmek yerine dönüşten önce yavaşlayıp yumuşak bir geçiş yapar.
* [İvmelenmeyi (Acceleration)](../speed/acceleration_print.md) düşür. Kafa köşeye yaklaşırken daha erken ve daha kontrollü yavaşlar (köşenin tam ucundan geçerkenki hız değişmez; onu Jerk ayarı belirler).
* [Boşta hareket hızını (Travel Speed)](../speed/speed_travel.md) azalt. Nozul önceden basılmış yerlerin üzerinden geçerken sürterse uyguladığı darbe kuvveti azalır.
* [Z sıçramasını (Z Hop)](../travel/retraction_hop_enabled.md) aç. Parça üzerinde oluşan küçük plastik topakları veya kalkma (warping) yüzünden yukarı taşan yerler varsa nozul bunlara çarpmadan üzerinden atlar.
