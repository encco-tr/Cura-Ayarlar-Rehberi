Katman Birleşim İzi / Dikiş İzi (Seam)
====
Yazıcı dış duvarları kapalı bir halka şeklinde basar; ancak her turun başladığı ve kapandığı bir nokta olmak zorundadır. Çizginin başıyla sonu tam pürüzsüz kapanmazsa yüzeyde yukarıdan aşağıya uzanan belirgin bir katman birleşim izi (dikiş izi) oluşur. Bu izi tamamen yok etmek zordur ama görünmeyecek bir yere saklamak ya da iyice küçültmek mümkündür.

![Yüzeyde yukarıdan aşağıya uzanan uzun bir katman birleşim izi](../../../articles/images/seam.jpg)

Bunu, nozulun bir üst katmana çıkarken kısa bir an duraklamasıyla oluşan [topaklanma (blob)](blobs.md) iziyle karıştırmamak gerekir. Cura'da bu ayarlar geçmişten gelen bir isimlendirme hatasıyla "Z Dikiş İzi (Z Seam)" diye geçse de aslında normal duvar birleşim izinin nereye konulacağını yönetir.

Dikiş izinin yerini gizleme
----
Birleşim izini tamamen önlemek zor olsa da göze batmayacak bir köşeye saklamak genellikle çok kolaydır.

* **Köşelere gizleme:** İzin yerini seçmek için ana ayar [Z Dikiş İzi Hizalaması](../shell/z_seam_type.md) ayarıdır. İz en iyi keskin köşelerde kaybolur. [Dikiş İzi Köşe Tercihi](../shell/z_seam_corner.md) ile nasıl bir köşe seçileceğini ayarlayabilirsiniz:
  * *Gizle (Hide Seam)* veya *Akıllı Gizleme (Smart Hiding)*: İzi mümkün olduğunca içe bakan keskin köşelere saklar.
  * *Dikiş İzini Açığa Çıkar (Expose Seam)*: Modelde iç köşe yoksa izi dışa bakan sivri bir köşeye alır; düz bir duvarda durmasından çok daha az göze batar.
* **İzi elle belirleme:** Otomatik seçim hoşunuza gitmezse *Kullanıcı Tanımlı (User Specified)* seçeneğini açıp [X](../shell/z_seam_x.md) ve [Y](../shell/z_seam_y.md) koordinatları vererek izi doğrudan modelin arka tarafı gibi görünmeyen bir noktasına yönlendirebilirsiniz.
* **Yüzeye dağıtma:** Hiçbir köşe yoksa *Rastgele (Random)* seçeneğiyle birleşim noktasını her katmanda farklı yere dağıtabilirsiniz. Düz bir çizgi kalmaz ama yüzeyde yer yer ufak noktacıklar oluşabilir.

Dikiş izini küçültme ve temiz kapatma
----
İzin yerini gizlemenin yanında, duvar halkasının kapanışını daha temiz hale getirerek izi inceltebilirsiniz:

* **[Dış Duvar Silme Mesafesi (Outer Wall Wipe Distance)](../shell/wall_0_wipe_dist.md) ayarını hafifçe artırın:** Nozul duvar halkasını kapattıktan sonra kısa bir mesafe daha çizgi boyunca ilerlemeye devam eder. Bu sayede birleşim yerinde boşluk kalması önlenir. *Dikkat:* Bu değeri fazla artırırsanız birleşim noktasına ekstra plastik yığılır ve iz tekrar belirginleşir.
* **[Çizgi bitmeden akışı erken kesme (Coasting)](../experimental/coasting_enable.md) özelliğini açın:** Yukarıdaki yöntemin tam tersidir; duvar halkası kapanmadan hemen önce filament itmeyi durdurur ve nozul içindeki basıncı düşürür. Nozul başlangıç noktasına ulaştığında içerideki basınç azaldığı için daha önce donmuş olan çizginin üzerine fazladan plastik taşmaz ve dışa doğru şişme azalır.
* **Dış duvarı daha [yavaş](../speed/speed_wall_0.md) basın:** Hızı düşürdüğünüzde erimiş plastik daha dengeli akar ve turun sonu daha temiz kapanır.
