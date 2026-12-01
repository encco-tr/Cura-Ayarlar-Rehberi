Katman Ayrılması (Layer Splitting)
====
3D baskıların en zayıf noktası genellikle katmanların birbirine tutunma gücüdür. Baskı sırasında ya da baskı bittikten hemen sonra katmanlar birbirinden kopup açılıyorsa buna katman ayrılması (layer splitting / delamination) denir.

![Bu kabın yan duvarında oluşan katman ayrılması](../../../articles/images/layer_splitting.jpg)

Katman ayrılmasını çözmek bazen uğraştırabilir çünkü parça her zaman en zayıf bulduğu yerden açılır. Aşağıdaki önerilerin amacı, filament akışını daha kararlı hâle getirip katmanlar arasındaki zayıf halkaları ortadan kaldırmaktır.

Çarpılma ve Kalkma (Warping)
----
Katman ayrılmalarının büyük bölümü [çarpılma ve kalkma (Warping)](warping.md) yüzünden olur. Özellikle yarı kristal yapıdaki plastikler soğurken büzüşüp ciddi oranda çekme yapar. En sık görülen durum ilk katmanların tabladan kalkmasıdır ve bu tek başına katmanları ayırmaz; ancak çekme ve büzüşme üst katmanlarda yaşanırsa katmanlar birbirinden ters yöne doğru çekilip ortadan yarılır.

Üst katmanlardaki büzüşmeyi ve ayrılma riskini azaltmak için şunları yapabilirsin:
* [Üst ve alt yüzey desenini](../top_bottom/top_bottom_pattern.md) eş merkezli (Concentric) yap. Düz çizgili (Lines) desende tüm çizgiler aynı yönde çekme yaptığı için katmanları tek bir yöne doğru büker; eş merkezli desen ise bu gerilimi her yöne dağıtarak azaltır.
* [Baskı kabini sıcaklığını](../material/build_volume_temperature.md) artır. Sıcak bir ortam plastiği yavaşça soğutup [tavlama (annealing)](https://en.wikipedia.org/wiki/Annealing_%28glass%29) etkisi yaratarak büzüşmeyi azaltır. Bunun için yazıcının kapalı kabinli olması gerekir.
* Açık bir yazıcın varsa [rüzgar koruma duvarı (Draft Shield)](../experimental/draft_shield_enabled.md) açabilirsin. Kapalı kabin kadar etkili olmasa da parça etrafındaki sıcak havayı içeride tutmaya yardımcı olur.
* 3D modelde keskin köşelerden kaçın. Keskin köşelere küçük bir yuvarlatma (fillet) eklemek, üst ve alt yüzey çizgilerinin alttaki dış duvarları doğrudan çekip ayırmasını engeller; ayrılmalar çoğunlukla tam bu köşelerden başlar.
* Mümkünse daha az çekme yapan bir filament seç. Örneğin PLA, polipropilene göre çok daha az çekme yapar. Tabii malzeme seçimin parçanın kullanım amacına bağlıysa bunu değiştirmek her zaman mümkün olmayabilir.

Yetersiz Baskı Basıncı
----
Katmanların birbirine sağlam kaynaması için eriyik plastiğin alttaki katmanın üzerine yeterince bastırılması gerekir. Nozul az filament basıyorsa ya da plastiği alttaki katmana iyi sıkıştıramıyorsa katmanlar zayıf tutunur ve kolayca ayrılır. Hemen yarılma olmasa bile parça dayanıklılığını ciddi şekilde kaybeder.

Bu durum özellikle dış duvarlarda sorun çıkarır. Üst ve alt yüzeyler geniş alan kapladığı için kolay ayrılmaz; iç dolgu ise genelde çok hızlı, seyrek ve her katmanda tam üst üste binmeyecek şekilde basıldığı için katman tutunmasının asıl yükünü dış duvarlar taşır.

Yeterli baskı basıncını sağlamak için önce [eksik filament akışı (Underextrusion)](underextrusion.md) olmadığından emin olmalısın. Eksik akışa yol açan her şey burada etkilidir ama katman ayrılmasında özellikle şu noktalara dikkat etmelisin:
* Baskıyı yarıda duraklatıp devam ettiğinde filament akışının tekrar oturması biraz zaman alır. Pause at Height eklentisindeki <!--if cura_version >= 4.7-->bir katmanı yeniden bas (Redo a layer)<!--endif--><!--if cura_version < 4.7:son birkaç katmanı yeniden bas (Redo the last few layers)--> seçeneği, yukarı çıkmadan önce akışı tazeleyerek o katmanın zayıf kalmasını önler.
* [Duvar basma hızını (Wall Speed)](../speed/speed_wall.md) düşür. Yavaş basılan duvarlarda akış daha düzenli olur; hem eksik akış hem de zayıf nokta oluşma ihtimali azalır.
* [Katman yüksekliğini (Layer Height)](../resolution/layer_height.md) veya [duvar çizgi genişliğini (Wall Line Width)](../resolution/wall_line_width.md) azalt. Yüksek akış hızları daha fazla nozul basıncı ister; yazıcı bu basıncı sağlayamazsa kalın katmanları veya geniş çizgileri tam dolduramaz ve parça zayıf kalır.
* [Baskı sıcaklığını (Printing Temperature)](../material/material_print_temperature.md) biraz artır. Daha sıcak basılan plastik çizginin ortasında toplanmak yerine yanlara daha iyi yayılır ve alttaki katmanla daha geniş temas kurar.
* [Geri çekme mesafesini (Retraction Distance)](../travel/retraction_amount.md) azalt. Çok uzun geri çekmelerde nozul içinde plastik sızıntısı artar ve akış kesintiye uğradığı için devamında akışın toparlanması gecikir. Mesafeyi kısaltmak, yükseklik boyunca dengesiz akış kaynaklı zayıf katman oluşumunu azaltır.

Yetersiz Temas Yüzeyi
----
Katmanların tutunma gücü, malzemenin yapışma kuvveti ile temas ettiği yüzey alanının çarpımına bağlıdır. Yani temas alanı ne kadar geniş olursa katmanların ayrılma ihtimali o kadar düşer.

Bunu artırmanın en etkili yolu [duvar kalınlığını (Wall Thickness)](../shell/wall_thickness.md) yükseltmektir. Daha fazla dış duvar sırası basmak temas alanını ciddi şekilde büyütür. Duvarlar zaten daha yavaş basıldığı ve ayrılmanın başladığı dış bölgede yer aldığı için tutunmayı güçlendirmede çok etkilidir; ancak baskı süresini ve filament tüketimini de belirgin şekilde artırır.

Büyük parçalarda çekme kuvveti yüksekken tek duvar ve sıfır iç dolguyla baskı almak sıkça sorun çıkarır; tek duvar büzüşme kuvvetine dayanamayıp içeri veya dışarı doğru bükülür. Böyle durumlarda tek duvar ve sıfır iç dolgu basan [spiralize (vazo) modunu](../blackmagic/magic_spiralize.md) kapatıp, benzer görünüm için iki dış duvar sırası ve %0 iç dolguyla basmayı tercih edebilirsin.

Birbirine Uymayan Malzemeler
----
Çoklu malzeme veya farklı plastik türleriyle baskı alıyorsan, kullandığın plastiklerin birbirine gerçekten yapıştığından emin ol. Çekme oranları birbirinden çok farklı olan ya da kimyasal olarak birbirini iten plastikler bir arada tutunmaz. Bu uyumsuzluk baskının ortasında geniş ve düz bir birleşim yüzeyinde denk gelirse parça tam oradan ikiye ayrılır.

Bunu önlemek için iki farklı malzemenin birleştiği yere mekanik olarak birbirine geçecek (kilitli) bir bağlantı tasarlayabilirsin. İki malzemeyi sanki ayrı ayrı basılıp sonra birbirine geçirilecekmiş gibi iç içe kilitlenecek şekilde modellemek ayrılmayı önler.
