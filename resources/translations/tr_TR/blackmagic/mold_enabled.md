Kalıp Modu (Mold)
====
Bu ayar, modelin kendisini basmak yerine içine silikon, mum veya çikolata gibi başka bir malzeme dökebileceğin negatif bir kalıp üretir. [Hızlı Döküm (Rapid Casting)](https://en.wikipedia.org/wiki/Rapid_casting) işleri için modeli doğrudan döküme uygun hale getirir.

![Dökümünü yapmak istediğin örnek bir model](../../../articles/images/mold_enabled_shell.png)
![Aynı modelin Cura ile oluşturulmuş kalıbı](../../../articles/images/mold_enabled_mould.png)

Cura, modelin şeklini kalıbın içinde boşluk olarak bırakır. Bu boşluğun etrafını [En Az Kalıp Genişliği (Minimal Mold Width)](mold_width.md) ayarıyla belirlediğin kalınlıkta bir duvarla sarar; üst ve altını ise [Kalıp Tavan Yüksekliği (Mold Roof Height)](mold_roof_height.md) kadar kapatır. Malzemeyi dökebilmen için en tepe noktası açık bırakılır; aynı şekilde en alt kısım da açık kalır çünkü döküm sırasında kalıbı yazıcı tablasının üzerinde tutman beklenir.

Kalıp Tasarlarken Dikkat Edilecekler
----
Cura'nın otomatik kalıp üretimi her detayı kendisi çözmez; şu eksiklere önceden hazırlıklı olmalısın:
* **Hava ve döküm kanalları:** Cura modeldeki tüm çıkıntılar ve tepe noktaları için otomatik döküm ağzı açmaz. Gerekli gördüğün yerlere modele dikey çubuklar ekleyip sonradan boşluk kalmasını sağlamalısın.
* **Çekme payı:** Döküm malzemesi soğurken çekiyorsa, modelin en yüksek noktasına bile fazladan malzeme besleyecek uzun bir döküm ağzı eklemen gerekir.
* **Tek parça çıkar:** Kalıp her zaman tek parça üretilir. Çoğu modelde döküm donduktan sonra parçayı çıkarabilmek için kalıbı kırıp parçalaman, ısıtarak eritmen ya da PVA gibi suda eriyen bir filamentle basıp suda çözmen gerekir.
* **Destek çubuğu veya tel ekleme:** Kalıbı güçlendirmek için içine tel veya çubuk koymak istiyorsan, modeline bunlara uygun ekstra delikler/kanallar tasarlayıp baskıdan sonra yerleştirebilirsin.
* **Ters eğimler (undercut):** Cura ters açılı girintiler için uyarı vermez. Bu girintilere malzemenin dolması ve havanın çıkması için ekstra hava kanalları açman, ayrıca donduktan sonra kalıbı kırmayı göze alman gerekir.

Kalıp Hangi Filamentle Basılmalı?
----
İyi bir 3D baskı kalıbı şu özelliklere sahip olmalıdır:
* Sert ve esnemeyen yapıda olmalı,
* Yüksek sıcaklığa dayanmalı,
* Döküm malzemesiyle kimyasal tepkimeye girip yapışmamalı,
* Soğurken çekme (büzülme) yapmamalıdır.

Parçayı çıkarırken kalıbı yok etmen gerekecekse kolay kırılan gevrek bir filament ya da PVA gibi suda/kimyasalda eriyen bir malzeme seçebilirsin.

İçine Ne Dökebilirsin, Ne Dökemezsin?
----
3D yazıcı kalıplarıyla uyumlu malzemeler:
* **Silikon:** Plastiklere yapışmaz, kalıptan kolay ayrılır ve esnek olduğu için ters girintilerden bile rahatça çıkar. Isıya dayanıklı olduğu için gerekirse dış plastik kalıbı eritip silikonu kurtarabilirsin. Ancak silikon içindeki hava kabarcıklarını almak için vakum odası gibi ekipman gerekir.
* **Kum:** Yüksek ısıya dayanıklıdır ve dökerken ısıtma istemez. Bastığın kalıbın içine döküp bağlayıcı veya tutkal/çimento ile sabitledikten sonra, o kum kalıbı çok daha sıcak metaller dökmek için ikinci bir aşamada kullanabilirsin.
* **Alçı / Sıva (Stucco):** Kuma benzer ama daha ince tanelidir ve kendi bağlayıcısını içinde barındırır. Ekstra bağlayıcı gerekmez ama sonuç biraz daha kırılgan olabilir.
* **Mum:** Özel mumlar veya figürler dökmek için harikadır. Düşük sıcaklıkta eridiği için plastik kalıbı bozmaz, plastiğe yapışmaz ve kalıptan çıktıktan sonra kolayca şekillendirilir. Mum yapıyorsan donmadan önce fitili yerleştirmeyi unutma.
* **Çikolata:** Kişiye özel hediyelikler için birebirdir. Çikolatayı erime noktasının hemen üzerinde eritip kalıba dök, hava kabarcıkları çıksın diye hafifçe titreştir ve hemen buzluğa at (soğuk su banyosu içine koyarsan daha çabuk donar). Yaklaşık 5 dakika sonra dikkatlice çıkarabilirsin.

Filamentle basan 3D yazıcılar sadece ısıyla yumuşayan termoplastikler kullanır. Bu yüzden çok sıcak veya plastiğe yapışan şu malzemeler **doğrudan döküm için uygun değildir:**
* **Metaller:** Eriyik haldeki metalin ısısı plastik kalıbı anında eritir.
* **Plastiğe yapışan malzemeler:** Kalıp malzemesiyle aynı türde veya birbirine kaynayan plastikler kalıp ayırıcı sıksan bile kalıba kalıcı olarak yapışır.
* **Çok fazla çekme yapan malzemeler:** Donduktan sonra aşırı küçülen malzemeler formu bozar. Donmadan önce çekenler ise uzun bir döküm ağzından ekstra malzeme beslenirse idare edilebilir.
* **Epoksi reçine:** Soğuk dökülse bile iki bileşenin tepkimesi sırasında plastiği eritecek kadar ısı açığa çıkarır ve epoksi plastiğe çok güçlü yapışır.

Doğrudan dökülemeyen epoksi veya bronz gibi malzemeler için iki aşamalı çalışabilirsin: Önce modeli normal şekilde (kalıp modu kapalı) bas, ardından bu modelin etrafına alçı dökerek ısıya dayanıklı ikinci bir kalıp al ve asıl dökümünü ona yap.

Döküm Sırasında İpuçları
----
* **Hızlı soğut:** Kalıbı bastığın plastik ısıyı çok tutmaz ve düşük sıcaklıklarda yumuşayabilir. Döküm malzemesi geç soğursa kalıp yamulur ve parçayı çıkarmak zorlaşır. Soğumayı hızlandırmak için kalıbı buzlu su banyosuna oturtabilirsin.
* **Kalın kalıp ayırıcı kullan:** 3D baskı kalıpların iç duvarlarında katman çizgilerinden kaynaklı pürüzler olur ve bunlar parçanın çıkmasını zorlaştırır. İnce yağlar bu çizgileri doldurmaya yetmez; mum bazlı veya daha kıvamlı kalıp ayırıcılar sürmen daha iyi sonuç verir.
