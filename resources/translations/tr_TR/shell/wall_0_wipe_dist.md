Dış Duvar Silme Mesafesi (Outer Wall Wipe Distance)
====
Her dış duvar turu bittiğinde nozulun filament basmayı kesip çizginin başlangıç noktası üzerine doğru kısa bir mesafe daha ilerlemesini sağlar.

![Dış duvar tamamlandıktan sonraki kısa boş hareket](../../../articles/images/wall_0_wipe_dist.png)

Bu ayarın asıl amacı katman birleşim izini (dikiş izi) gizlemektir. Duvar turu biterken erimiş plastik nozulun biraz gerisinde kalır; bu küçük silme hareketi çizginin sonunu başlangıcıyla birleştirerek dikiş izindeki boşluğu kapatır.

Bu ayarı **kullandığınızda**:
* Küçük bir değer girmek katman birleşim izini (dikiş izi) biraz daha az belirgin hale getirir (tamamen yok etmese de yumuşatır).
* Değeri gereğinden fazla artırmanın ekstra faydası yoktur; aksine nozul içi boşalıp sızdırma yapacağı için sonraki kısımlarda geçici eksik akışa yol açabilir.

Bu işlem, duvar bitmeden önce akışı erken kesen [çizgi bitmeden akışı erken kesme (Coasting)](../experimental/coasting_enable.md) ayarının tam tersi mantıkla çalışır.
