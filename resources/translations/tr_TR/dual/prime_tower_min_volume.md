Temizleme Kulesi Minimum Hacmi (Prime Tower Minimum Volume)
====
Her ekstruder değişiminde temizleme kulesine en az ne kadar filament basılacağını ayarlar. Beklemede kalan nozuldan sızan plastiği telafi etmek, nozul basıncını geri kazandırmak ve tek nozullu sistemlerde önceki malzemeyi tamamen boşaltmak için bu hacme ihtiyaç duyulur.

![Kulede akıtılan minimum filament hacmi](../../../articles/images/prime_tower.svg)

Yazıcı yapısına ve değeri değiştirmene göre sonuçlar şöyle değişir:

- **Çift/çoklu nozullu yazıcılarda:** Amaç sadece diğer nozul çalışırken sızan plastiği yerine koymak ve nozul içi basıncını toparlamaktır. Az bir hacim genellikle yeter; ancak PETG gibi akışkan filamentler biraz daha yüksek değer ister. Değer **çok düşük** kalırsa, nozul değişiminden hemen sonra parçada [eksik filament akışı (underextrusion)](../troubleshooting/underextrusion.md) görürsün.
- **Tek nozula çoklu filament giren yazıcılarda:** Eski filamenti geri çeksen bile sıcak bölgenin altında erimiş biraz plastik mutlaka kalır. Yeni filament itildiğinde eskiyle karışacağı için, önceki malzeme tamamen dışarı atılana kadar çok daha yüksek bir temizleme hacmi gerekir. Değer **düşük** kalırsa renkler birbirine karışır veya suda eriyen destek kullanıyorsan parçada çukurlar kalır.
- **Değeri artırırsan:** Renk karışımı ve eksik akış riski azalır; ancak baskı süresi uzar ve daha fazla filament harcanır.
- **Duvar sırası ve üst sınır:** Cura kulenin duvar sıralarını yarım bırakmayıp tamamladığı için gerçekte basılan miktar bundan biraz fazla olabilir. Ayrıca her ekstruder için ayrı hacim girilebilir; fakat basılabilecek miktar [Temizleme Kulesi Boyutu](prime_tower_size.md) ile sınırlıdır (kule o katmanda tamamen dolduysa değeri daha da artırmak etki etmez).
