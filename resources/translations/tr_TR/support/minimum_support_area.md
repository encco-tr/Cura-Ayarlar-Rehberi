Minimum Destek Alanı (Minimum Support Area)
====
Herhangi bir katmandaki destek parçasının kaplayabileceği en küçük alanı belirler; bir destek parçası bu alandan küçük kalırsa o bölgede destek hiç basılmaz.

![Alan filtresi yok (minimum alan 0)](../../../articles/images/minimum_support_area_0.png)
![Küçük destek parçaları iptal edilmiş](../../../articles/images/minimum_support_area_10.png)

Çok ince destek sütunları baskı sırasında kolayca devrilir ve devrildiğinde modelin üzerine plastik topakları bulaştırır. Zaten bu kadar ince sütunlar genellikle destek olmadan da çıkabilecek küçük detayların altında oluşur.

- **Artırdığında:** İnce destek sütunları temizlenir; filament ve süreden biraz tasarruf edersin. Asıl faydası, devrilme riski olan zayıf destekler kalktığı için baskı güvenilirliğinin artmasıdır. Ancak çok küçük çıkıntılar desteksiz kalacağı için o ufak detaylarda sarkma olabilir.
- **Dikkat edilmesi gereken yan etki:** Yukarı doğru daralan veya kemer şeklindeki parçalarda, desteğin alt kısmı geniş olduğu için basılır ama üst ucu minimum alanın altında kaldığı için silinebilir. Bu durumda tam destek beklediğin uç kısım havada kalabilir.

![Üst katmanlardaki alan çok küçük kaldığı için kemerin ucu desteklenmemiş](../../../articles/images/minimum_support_area_problem.png)
