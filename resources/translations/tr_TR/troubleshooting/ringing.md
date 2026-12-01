Yüzeyde Dalgalanma ve Hayalet İzler (Ringing / Ghosting)
====
Dalgalanma (Ringing veya Ghosting), düz bir yüzeydeki küçük detayların ya da keskin köşelerin hemen ardından başlayıp yüzeye yankı gibi yayılan dalgalı gölge izleridir.

![Yüzeydeki dalgalanma ve hayalet izler](../../../articles/images/ringing.jpg)

Neden Olur?
----
Bu sorunun tek sebebi yazıcıdaki mekanik titreşimlerdir. Özellikle baskı kafası ani yön değiştirirken oluşan sarsıntı, yazıcı şasesinin doğal titreşim frekansıyla çakışırsa izler iyice belirginleşir.

* **Şase ve kafa ağırlığı:** Pahalı yazıcılarda ağır, kapalı ve sertleştirilmiş çelik şaseler titreşimi emer. Uygun fiyatlı yazıcılarda gövde daha hafif olduğu için dalgalanma daha kolay görülür. Ayrıca motoru gövdede olan Bowden sistemli kafalar hafif olduğu için, motoru doğrudan kafanın üzerinde taşıyan Direct Drive sistemlere kıyasla genelde daha az titreşim üretir.
* **Dikey tabla titreşimi:** İzler yüzeyde yatay gibi görünse de sorun her zaman yatay hareketten çıkmaz. Baskı tablasının nozula göre yukarı-aşağı titremesi, basılan plastiğin bir an daha çok ezilip genişlemesine, bir an daha ince kalmasına yol açarak yine dalgalı bir yüzey oluşturur.

Donanım Çözümleri (Önce Yazıcıyı İyileştir)
----
Cura'da hızdan ödün vermeden önce mekanik tarafta birkaç basit iyileştirme yapmak, baskı kalitesini süreyi uzatmadan doğrudan artırır:

* **Titreşim emici koy:** Yazıcının ayaklarının altına kauçuk takoz veya yumuşak bir sünger/köpük blok yerleştir. Bu hem masanın titreşimini yazıcıya iletmez hem de yazıcının masayı sallayıp kendi titreşimini artırmasını engeller.
* **Kayışları ger:** X ve Y ekseni kayışları gevşekse lastiğin esnemesi yüzünden baskı kafası her dönüşte yaylanıp titrer. Kayışların gergin olduğundan emin ol.
* **Sallanan parçaları sabitle:** Bowden borusu veya kablo demeti gibi esnek parçalar hareket sırasında sağa sola savruluyorsa, uygun noktalardan cırt kelepçe ile sabitle.
* **Şaseye ağırlık ekle:** Yazıcının gövdesini ağırlaştırmak (örneğin altına kalın bir mermer veya beton karo koymak) ataleti artırır ve gövdenin kolayca titremesini engeller.
* **Gövdeyi güçlendir:** Şaseye ekstra metal destek profilleri veya çapraz gergi çubukları ekleyerek esnemeyi azalt. Bu parçaları kendin 3D yazıcıda basmayı da düşünebilirsin; ancak plastik sürekli yük altında zamanla esneyebileceği için metal parça kullanmak daha kalıcı olur.

Cura Çözümleri (Ayarlarla Ne Değişir?)
----
Donanım tarafında yapacakların bittiyse Cura ayarlarıyla sarsıntıyı azaltabilirsin.

**Hız ve ivmeyi düşürmek (süreyi uzatır ama yüzey temizlenir):**
* Maksimum [baskı hızını](../speed/speed_print.md) düşürmek, kafanın sert hızlanma-yavaşlama sürelerini kısaltır.
* [İvmelenmeyi (Acceleration)](../speed/acceleration_print.md) azaltmak doğrudan sarsıntının şiddetini düşürür ve dalgalanmayı belirgin şekilde azaltır.
* [Köşe dönüş sertliğini (Jerk)](../speed/jerk_print.md) düşürmek, kafanın köşelerde neredeyse hiç yavaşlamadan sertçe dönmesini engeller. Değer azaldıkça kafa köşelere daha yumuşak girip çıkar; bu da keskin, sık dalgalanmaları yok eder (çok düşük değerler yalnızca hafif, geniş salınımlara dönüşebilir).

**Titreşim yaratan hareketleri kapatmak:**
<!--if cura_version<5.0:* [Boşluk doldurma](../shell/fill_perimeter_gaps.md) tekniğini kapat ve [ince duvarları basma](../shell/fill_outline_gaps.md) ayarını kullanma; bu seçenekler çok kısa çizgiler ve ekstra boşta geçişler üreterek ardından basılacak duvarlarda titreşime yol açabilir.-->
* Baskı kafası yerine tablası aşağı-yukarı hareket eden bir yazıcın varsa [Z sıçramasını (Z Hop)](../travel/retraction_hop_enabled.md) kapat. Her sıçramadan sonra tabla bir süre daha yukarı-aşağı titremeye devam eder.

**Duvar sırası ve model açısı:**
* Dış duvara geçmeden önce [dış duvardan önce iç duvarları](../shell/outer_inset_first.md) basmayı tercih et. Böylece diğer hareketlerden kalan sarsıntı iç duvarlarda sönümlenir, göz önünde olan en dış duvar temiz çıkar.
* Yazıcının eksen geometrisine göre titreşim farklı yönlerde daha iyi emilebilir; modeli tablada 45 derece döndürüp basmak da dalgalanmayı azaltabilir.
