Z Dikiş İzi Hizalama (Z Seam Alignment)
====
Her katmandaki duvar sırasının başlayıp bittiği noktada oluşan katman birleşim izinin (dikiş izinin) model üzerinde nereye yerleştirileceğini seçmenizi sağlar.

Nozul kapalı bir daire bile çizse, filament akışının başlayıp bittiği noktada mutlaka hafif bir iz kalır. Bu ayarla dikiş izini görünmeyen bir yere saklayabilir, tek bir hatta toplayıp sonradan temizleyebilir ya da yüzeye dağıtabilirsiniz.

Kullanıcı Belirtmeli (User specified)
----
![Kullanıcı belirtmeli](../../../articles/images/z_seam_type_user.png)

Dikiş izinin yerini kendiniz seçersiniz; Cura izi belirlediğiniz konuma en yakın köşeye hizalar. İzler üst üste aynı hatta toplandığı için maket bıçağı veya zımparayla temizlemesi kolaydır. Varsayılan olarak yazıcının arka tarafı seçilidir; çünkü modeller genelde ön yüzü kullanıcıya bakacak şekilde dizildiği için izin arkada gizlenmesi hedeflenir.

En Kısa (Shortest)
----
![En kısa](../../../articles/images/z_seam_type_shortest.png)

Nozulun bir önceki noktadan yeni duvar sırasına geçerken yapacağı boş hareketi en kısa mesafede tutar.

* **Süre ve görünüm:** Boş gezinme yolu kısaldığı için baskı süresi biraz hızlanır ve nozul yolda daha az plastik sızdırdığından dikiş izi biraz daha küçük kalır.
* **Köşe uyumu:** Tam en yakın noktayı körü körüne seçmez; hem boş hareketi kısa tutacak hem de [Dikiş İzi Köşe Tercihi](z_seam_corner.md) ayarına uyacak en uygun köşeyi bulur.

Rastgele (Random)
----
![Rastgele](../../../articles/images/z_seam_type_random.png)

Her katmanda dikiş izi için çevrede rastgele farklı bir nokta seçilir.

* **Görünüm:** Dikiş izi tek bir çizgi halinde belli olmaz ama katman noktaları tüm yüzeye dağıldığı için yüzey genel olarak biraz daha pürüzlü ve benekli görünebilir.

En Keskin Köşe (Sharpest corner)
----
![En keskin köşe](../../../articles/images/z_seam_type_sharpest.png)

Dikiş izini, [Dikiş İzi Köşe Tercihi](z_seam_corner.md) ayarına uygun şekilde bütün duvar sırasındaki en keskin iç veya dış köşeye yerleştirir.

* **Artısı ve riski:** Nozul bu köşeye gitmek için biraz daha uzun boş hareketler yapabilir, ancak dikiş izini köşeye gizleme veya dış köşede toplayıp temizleme konusunda en net sonucu verir.
