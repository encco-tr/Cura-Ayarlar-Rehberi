Göreceli Filament Akışı (Relative Extrusion)
====
G-code dosyasında yazıcıya filamenti ne kadar iteceğini söylerken başlangıçtan itibaren toplam mesafeyi mi, yoksa sadece o satırda basılacak miktarı mı yazacağını seçer. Normalde Cura hem kafa hareketlerini hem de filament itme değerlerini başlangıca göre mutlak olarak yazar; bu ayarı açarsanız filament miktarı her satırda sıfırdan hesaplanır.

* **Kapalıyken (Mutlak Akış):** Baskı başlangıcındaki filament konumu `0` kabul edilir. Baskı ilerledikçe sayı sürekli büyür; her satır bir önceki konumun üzerine eklenir. Herhangi bir yuvarlama hatası olursa bir sonraki satırda otomatik olarak düzelir.
* **Açıkken (Göreceli Akış):** G-code'daki her hareket satırı, yalnızca o çizgi için gereken filament miktarını içerir. Baskı sonrası G-code dosyasını elle düzenlemek (araya parça eklemek, silmek veya akış oranını değiştirmek) çok kolaylaşır; `G92` komutuyla konumu sıfırlamanız gerekmez.
* **Dikkat edilecekler:** Göreceli modda dilimleyicide, anakart yazılımında veya hareket sırasında çok ufak yuvarlama hataları birikirse, çok az da olsa fazla ya da eksik plastik basmaya yol açabilir. Ayrıca her yazıcı yazılımı göreceli akışı desteklemez.

**Mutlak akış seçili olsa bile Cura, yazıcı anakartında sayısal yuvarlama hatası birikmesini önlemek için her 10 metrede bir filament sayacını otomatik olarak sıfırlar.**
