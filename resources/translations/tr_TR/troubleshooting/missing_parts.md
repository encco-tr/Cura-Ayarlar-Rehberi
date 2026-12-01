Baskıda Eksik Parçalar Çıkması (Missing Parts)
====
Dilimleme sonrası katman önizlemesinde (ya da şanssızsanız baskı sırasında) modelin bazı kısımlarının hiç basılmadığını görebilirsiniz. Bunun birkaç farklı nedeni vardır; en yaygın sebeplerini ve çözümlerini aşağıda bulabilirsiniz.

Hatalı / Açık Yüzeyli Modeller (Non-manifold meshes)
----
Bazı 3D modellerin dış yüzeyinde küçük delikler veya iç kısmında fazladan kopuk yüzeyler bulunur. Bu durum Cura'nın kafasını karıştırır; çünkü nerenin modelin içi, nerenin dışı olduğu net olarak anlaşılmaz. Cura kesit alırken dışarıdan içeri doğru sayar: geçtiği ilk yüzeyden içeri girer, ikincisinden dışarı çıkar, üçüncüsünden tekrar içeri girer. Yüzeyde boşluk varsa ya da ortada başıboş duran fazladan bir parça bulunuyorsa, modelin hangi tarafının dolu sayılacağı belirsizleşir.

![Hatasız modelde nerenin iç kısım olduğu nettir](../../../articles/images/manifold_correct.svg)
![Hatalı modelde iç hacim belirsiz kalır](../../../articles/images/manifold_incorrect.svg)

Gerçek dünyada var olamayacak bu tarz açık veya hatalı parçalara "non-manifold" (kapalı hacim oluşturmayan) model denir. Cura küçük boşlukları otomatik kapatmaya çalışır; ancak düzeltemediği yüzeyleri baskıdan tamamen çıkarır ([Yüzey Modu (Surface Mode)](../blackmagic/magic_mesh_surface_mode.md) ile bunları dahil etmediğiniz sürece). Bu hatalı bölgeler 3D sahnede benekli bir desenle veya Hazırla (Prepare) ekranındaki X-ışını (X-ray) görünümünde kırmızı renkle gösterilir. Tek sayıda yüzeye denk gelen bozuk alanlar farklı renkte boyandığı için modeldeki sorunu kolayca fark edebilirsiniz. Kalıcı çözüm için bu modelleri bir CAD veya 3D modelleme programında onarmanız gerekir.

![Hatalı modeller X-ray görünümünde kırmızı bölgelerle gösterilir](../../../articles/images/x_ray.png)

Cura normalde modelin hatasız ve kapalı olduğunu varsaysa da, bazı durumlarda kendi içinde onarım yapabilir. Şu ayarları deneyebilirsiniz:
* [Kapsamlı Yüzey Birleştirme (Extensive Stitching)](../meshfix/meshfix_extensive_stitching.md): Modelin dışına yapışmış fazladan geometriler varsa bunları daha iyi toparlar, ancak dilimleme süresini biraz uzatır.
* [Kopuk Yüzeyleri Koru (Keep Disconnected Faces)](../meshfix/meshfix_keep_open_polygons.md): Açık kalan tüm kenarları düz bir çizgiyle kapatır. Küçük deliklerde çok işe yarar; fakat büyük boşluklar varsa modelin şeklini garipleştirebilir.
* Son çare olarak [Yüzey Modu (Surface Mode)](../blackmagic/magic_mesh_surface_mode.md) ile delikli parçaları sadece tek bir dış duvar halinde, içi boş olarak basabilirsiniz. Parçanın içi neresi belli olmadığı için iç dolgu veya alt/üst yüzey atılmaz, ama en azından dış hattı basılmış olur ve bazı durumlarda idare eder bir sonuç verir.

Bu ayarlar da istediğiniz sonucu vermezse modeli bir 3D modelleme programında elle düzeltmeniz gerekir.

Çok İnce Detaylar (Thin parts)
----
Modelde aşırı ince detaylar varsa, 3D yazıcının nozulundan çıkan kalın plastik çizgileriyle her detayı basmak mümkün olmaz. Cura, modelin dış sınırlarının içine çizgi sığdırmaya çalışır. Sığdıramadığı yerleri hiç basmaz ve bu da baskıda eksik parça varmış gibi görünmesine yol açar.

Bu sorunu çözmek için şunları yapabilirsiniz:
<!--if cura_version>=5.0-->* [İnce Duvarları Bas (Print Thin Walls)](../shell/fill_outline_gaps.md) ayarını açın. Yazıcının çok ince kısımlar için daha ince çizgiler kullanmasını sağlar; ancak bu ince duvarlar modelde tasarlanandan biraz daha kalın çıkabilir.<!--endif-->
* [Çizgi Genişliğini (Line Width)](../resolution/line_width.md) azaltın. İnce duvarlı veya ince bağlantılı bir parça basıyorsanız, çizgi genişliğinin bu kısmın en dar yerinden biraz daha küçük olduğundan emin olun. Yalnız genişliği gereğinden fazla düşürmek, plastik akışının yetmemesine ve [eksik filament akışına (underextrusion)](underextrusion.md) neden olabilir. Çizgiyi daha da inceltmek için daha küçük çaplı bir nozul takmanız gerekir.
* Baskıya biraz [Yatay Genişletme (Horizontal Expansion)](../shell/xy_offset.md) ekleyin. Tüm modeli her yönden biraz kalınlaştırır; böylece çok ince kısımlar basılabilir hale gelir. Ancak her yer kalınlaşacağı için ölçü hassasiyeti ve ince detaylar bozulur.
<!--if cura_version<5.0:* [İnce Duvarları Bas (Print Thin Walls)](../shell/fill_outline_gaps.md) ayarını açın. Modelin geri kalanındaki çizgi genişliğini değiştirmeden ince yerleri çok ince çizgilerle doldurmaya çalışır. Fakat plastik akışında büyük değişimlere yol açtığı için duvarları her zaman düzgün ve pürüzsüz basmayabilir.-->
* Modeli yazıcınıza göre düzenlemeyi düşünün; tasarımdaki her parçanın en az kullandığınız çizgi genişliği kadar kalın olmasını sağlayın.
