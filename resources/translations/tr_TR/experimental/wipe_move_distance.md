Temizleme Hareket Mesafesi (Wipe Move Distance)
====
Nozulun temizleme fırçası üzerinde yaptığı [her bir temizleme hareketinde](wipe_repeat_count.md) kaç milimetre ilerleyeceğini belirler.

* **Doğru mesafe:** Nozul başlangıçta [belirlenen X koordinatında](wipe_brush_pos_x.md), yani fırçanın hemen dış kenarında durur. Girilen mesafe, nozulu fırçanın üstünden geçirip tam diğer tarafına çıkaracak kadar olmalıdır.
* **Çok büyük seçince:** Gereksiz uzun hareketler yapar; hatta nozul baskı alanının içine geri dönüp [Z kaldırma açık değilse](wipe_hop_enable.md) modele çarpabilir.
* **Çok küçük seçince:** Nozul fırçanın üzerinden tam geçemediği için ucu yeterince temizlenmez.
* **Eksi değer girince:** Nozul ters yönde hareket eder. Seçtiğin [X koordinatına](wipe_brush_pos_x.md) bağlı olarak fırçayı doğru yönde süpürmek için eksi değer girmen gerekebilir.
