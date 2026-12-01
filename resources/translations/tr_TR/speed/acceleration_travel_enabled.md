Boşta Hareket İvmesini Aç (Enable Travel Acceleration)
====
Bu seçenek açık olduğunda, nozulun plastik basmadan yaptığı boş geçişler için ayrı bir ivme değeri kullanabilirsin. Açtığında devreye giren [Boşta Hareket İvmesi](acceleration_travel.md) ayarıyla bu hızlanmayı doğrudan yönetirsin.

Bu ayar kapalıyken boş geçişin ivmesi, nozulun gittiği hedefteki çizginin ivmesine göre belirlenir. Örneğin nozul iç dolguya gidiyorsa [İç Dolgu İvmesi](acceleration_infill.md), en dış duvara gidiyorsa [Dış Duvar İvmesi](acceleration_wall_0.md) kullanılır. Böylece nozul görünür ve hassas yüzeylere daha temkinli yaklaşır.

* **Açtığında:** Boş geçişlerde yüksek ivme kullanarak baskı süresinden ciddi tasarruf edersin; çünkü aynı yüksek ivmeyi baskı yaparken kullanmak yüzeyde [dalgalanma (ringing)](../troubleshooting/ringing.md) izlerine yol açar.
* **Kapattığında (Tercih edilebilecek durumlar):**
  * Cura, baskı ile boş geçiş arasında sürekli ivme değiştirip durmaz. Özellikle küçük duvar detaylarında ve karmaşık iç dolgularda anakartın işlem yükü hafifler, takılmaların önüne geçilir.
  * Yüksek ivmeli boş geçişten kalan sarsıntı tam durmadan yeni çizgiye başlanması engellenir; nozul dış duvar gibi hassas bölgelere daha sakin yaklaştığı için yüzeydeki dalgalanma azalır.
