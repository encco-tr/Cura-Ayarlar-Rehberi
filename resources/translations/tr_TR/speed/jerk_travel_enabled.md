Boş Gezme Köşe Dönüş Sertliğini Etkinleştir (Enable Travel Jerk)
====
Açık olduğunda, plastik basılmayan boş gezme hareketlerine kendine özel bir köşe dönüş sertliği verir; bu hızı [Boş Gezme Köşe Dönüş Sertliği (Travel Jerk)](jerk_travel.md) ayarı yönetir. Varsayılan olarak açıktır.

- **Açık tutarsan (süre avantajı):** Boş gezme hareketlerini yüksek köşe sertliğiyle yapıp zamandan tasarruf edersin; üstelik aynı yüksek değeri baskı sırasında kullansaydın oluşacak [dalgalanma/yankılanma izlerinden (ringing)](../troubleshooting/ringing.md) de kaçınmış olursun.
- **Kapatırsan ne değişir:** Boş gezme hareketi, nozulun gittiği hedefteki yapının değerini alır. Örneğin iç dolguya gidiyorsa [İç Dolgu Köşe Dönüş Sertliği](jerk_infill.md), dış duvara gidiyorsa [Dış Duvar Köşe Dönüş Sertliği](jerk_wall_0.md) kullanılır. Böylece nozul dış duvar gibi hassas bölgelere daha sakin yaklaşır.
- **Hangi durumlarda kapatmalısın:**
  1. Cura plastik basma ve boş gezme arasında sürekli bu değeri değiştiren komutlar gönderir (özellikle karmaşık iç dolguda ve ince duvar detaylarında). Yazıcının anakartı/yazılımı bu kadar sık komutu işlemekte zorlanıp takılma yapıyorsa kapatmak sorunu çözer.
  2. Çok yüksek boş gezme sertliği yazıcıyı fazla sarsar; nozul hedefe varıp basmaya başladığı anda bu titreşim henüz sönmemiş olabilir ve çizgi başında dalgalanma izi kalır. Kapatırsan hassas dış duvarlara daha yumuşak yaklaşılır.
