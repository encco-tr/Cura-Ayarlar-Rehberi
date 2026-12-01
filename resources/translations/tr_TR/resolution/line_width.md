Çizgi Genişliği (Line Width)
====
Nozulun tablaya döktüğü her bir plastik çizginin yatay genişliğidir. Çizgi genişliğini temel olarak nozul çapı belirlese de, basılan plastik miktarını biraz artırıp azaltarak nozul çapından hafifçe ince ya da kalın çizgiler basabilirsiniz.

![Çok ince çizgiler](../../../articles/images/line_width_small.png)
![Çok kalın çizgiler](../../../articles/images/line_width_large.png)

Çizgi genişliği baskı kalitesini ve süresini doğrudan etkileyen en kritik ayarlardan biridir:
* **Çizgiyi inceltirseniz:** İnce detaylar ve dar duvarlar çok daha net basılır, üst yüzey daha pürüzsüz görünür. Nozul çapından biraz dar çizgi basmak (ör. 0.4 mm nozulla 0.35 mm), nozulun yan çizginin kenarına hafifçe bindirip katmanları birbirine daha iyi kaynatmasını sağlar. Ancak baskı süresi ciddi şekilde uzar.
* **Çok fazla inceltirseniz:** Nozuldan yeterince hızlı plastik çıkamadığı için yüzey gerilimi plastiği damlacıklara böler; çizgiler kopuk kopuk ve aralıklı çıkar.
* **Çok fazla kalınlaştırırsanız:** Plastik yanlara tamamen yayılamadan nozul içi basınç aşırı yükselir ve çizgiler arasında boşluklar (eksik akış) kalır.
* **Güvenli aralık:** Çizgi genişliğini nozul çapının %60'ının altına düşürmemeniz ve %150'sinin üzerine çıkarmamanız önerilir; iki uçta da akış bozulur.

<!--if cura_version>=5.0-->İnce bölgelerde çizgi genişliği artık parçanın kalınlığına uyacak şekilde otomatik ayarlanır; parça kalınlığını çizgi genişliğinin tam katına denk getirmeye uğraşmanız gerekmez. Keskin köşelerde genişliğin nerede değişmeye başlayacağını [Duvar Geçiş Eşik Açısı](../shell/wall_transition_angle.md), çizgilerin en fazla ne kadar incelip kalınlaşabileceğini ise [Minimum Duvar Çizgi Genişliği](../shell/min_wall_line_width.md) ayarlar.<!--endif-->

<!--if cura_version<5.0:
Duvarların tam oturması için çizgi genişliğini ayarlama
----
İnce ama sağlam mekanik parçalar basarken parça kalınlığının çizgi genişliğinin çift katına denk gelmemesi sık karşılaşılan bir sorundur. Tam denk gelmediğinde Cura [Duvar Çakışmalarını Dengele](../shell/travel_compensate_overlapping_walls_enabled.md) ayarıyla bazı çizgilerin akışını kısar; bu da akışı dalgalandırıp dış görünümü bozar. Tam kat olup tek sayı çıkarsa da duvarlardan biri sıfırlanır.

Duvar sıralarını parçaya eşit ve temiz oturtmak baskıyı hem daha sağlam hem de daha düzgün yapar. Deneyimli kullanıcılar, istedikleri sayıda duvar sırasının boşluksuz sığması için çizgi genişliğinde ufak oynamalar yapar.

![Varsayılan çizgi genişliğinde duvarlar tam sığmaz ve bazı çizgiler diğerlerinden kalın çıkar](../../../articles/images/line_width_fit_bad.png)
![Çizgi genişliğini azaltmak duvarların eşit sığmasını sağlar](../../../articles/images/line_width_fit_good_small.png)
![Çizgi genişliğini artırmak da aynı şekilde işe yarar](../../../articles/images/line_width_fit_good_large.png)
-->
Filament akışını sabit tutma
----
Akıştaki büyük iniş çıkışlar yazıcılarda sorun çıkarır. Nozul içindeki erimiş plastik basınç altında olduğu için akış hızı anında değişmez; tepki gecikmeli gelir. Özellikle Bowden tüplü (uzaktan beslemeli) yazıcılarda tüp içindeki esneme bu gecikmeyi daha da büyütür. Sonuç olarak yüksek akışa geçerken eksik basma, düşük akışa geçerken fazla basma görülür.

Çizgi genişliği akış miktarını doğrudan değiştirdiği için, tüm çizgi genişliklerini birbirine ve nozul çapına yakın tutmak en doğrusudur. Genişliği belirgin şekilde değiştiriyorsanız, akışı dengede tutup ölçü doğruluğunu korumak için baskı hızını da buna göre ayarlamanız iyi olur.
