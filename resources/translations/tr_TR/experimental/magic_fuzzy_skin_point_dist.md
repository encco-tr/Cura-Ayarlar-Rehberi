Pütür Noktaları Arası Mesafe (Fuzzy Skin Point Distance)
====
Pütürlü yüzey modunda nozulun her yön değişimi arasında duvar boyunca ne kadar mesafe gideceğini belirler (pütür sıklığının tam tersi mantıkla çalışır).

* **Azaltınca:** Nozul çok kısa aralıklarla yön değiştirir, yani yüksek frekansta titreşir. Ortaya daha ince taneli ve sık bir pütürlü doku çıkar ama baskı süresi ciddi ölçüde uzar.
* **Artırınca:** Noktalar arası mesafe açılır, daha iri ve yumuşak dalgalı bir doku oluşur ve baskı hızlanır. Ancak mesafeyi çok büyütürsen kavisli ve yuvarlak yüzeyler düz çizgi parçalarından oluşacağı için köşeli görünebilir.

Not: Algoritma sınırları gereği [pütür kalınlığı](magic_fuzzy_skin_thickness.md) çok yüksekken bu mesafeyi aşırı küçültemezsin.
