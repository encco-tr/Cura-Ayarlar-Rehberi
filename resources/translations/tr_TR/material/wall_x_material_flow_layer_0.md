İlk Katman İç Duvar Akışı (Initial Layer Inner Wall Flow)
====
Bu ayar, ilk katmandaki sadece iç duvar sıralarının filament akış oranını değiştirmenizi sağlar. Tüm katmanı etkileyen [İlk Katman Akışı](material_flow_layer_0.md) yerine sadece ilk katmanın iç duvarlarına odaklanır.

Özellikle duvarları içten dışa doğru basıyorsanız, ilk basılan iç duvar çizgisi dış duvar ve tutunma kenarlığına (Brim) henüz tutunmadan tablaya tek başına ince bir hat olarak düşer ve kalkma riski taşır.

* **Değeri artırırsanız:** İlk iç duvar çizgileri tablaya daha sağlam yapışır. Akışı sadece iç duvarlarda artırdığınız için en dış kenarda taşma yapmaz, böylece [ilk katmanın tabana yayılması (fil ayağı)](../troubleshooting/elephants_foot.md) sorununa yol açmazsınız.
* **Değeri azaltırsanız:** İlk katman iç duvarları tablaya daha zayıf tutunur; özellikle iç duvarı önce basan profillerde çizgi nozulun peşinden kalkabilir.
