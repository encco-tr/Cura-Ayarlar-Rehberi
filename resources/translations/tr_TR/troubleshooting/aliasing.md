Yüzeyde Merdiven / Titreşim İzi (Aliasing)
====
Step motorlar sürekli dönmek yerine belirli adımlarla hareket eder ve iki adımın tam ortasında durma hassasiyetleri sınırlıdır. Bu yüzden X veya Y eksenine tam paralel değil de çok hafif açılı duran düz duvarlarda, motor adımlarından kaynaklanan düzenli bir çizgi deseni oluşabilir.

![Parçanın yan yüzeyinde görülen merdivenlenme ve titreşim deseni](../../../articles/images/aliasing.jpg)

Ev tipi 3D yazıcılarda motor çözünürlüğü milimetre başına yaklaşık 50 ile 200 adım arasındadır (adım başına ~10 mikron). Duvar, eksene örneğin 0,5° gibi çok küçük bir açıyla duruyorsa her 1,15 mm'de bir yana doğru tek adımlık geçiş yapılır. Tek başına bu 10 mikronluk basamak gözle görülmez ama yazıcı gövdesinin titreşimiyle birleşince (rezonans) yüzeyde belirgin çizgiler halinde ortaya çıkar.

Nasıl Önlenir?
----
Motor sürücüleri adım hassasiyeti, tork ve ses arasında denge kuran farklı modlarda çalışabilir. Bazı yazıcı yazılımları bunu hıza göre otomatik ayarlar, bazılarında ise başlangıç G-code'una `M350` komutu eklenerek değiştirilebilir; ancak Cura'da bunu hıza veya geometriye göre otomatik ayarlayan bir seçenek yoktur.

* **En kesin çözüm:** Modeli tabla üzerinde döndürün. Neredeyse düz duran bir duvarınız varsa ya eksenlere tam sıfır derece paralel hizalayın ya da birkaç derece belirgin açı vererek bu titreşim desenini ortadan kaldırın.
