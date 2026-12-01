Terimler Sözlüğü (Glossary)
====
Cura içinde ve 3D baskı dünyasında sıkça karşılaşacağın terimlerin günlük dildeki karşılıklarını burada bulabilirsin. Cura bazen aynı kavram için farklı yerlerde farklı isimler (eş anlamlılar) kullanabilir.

* **Uyarlanabilir Katmanlar (Adaptive layers):** Baskıyı gereksiz yere yavaşlatmadan, eğimli ve kavisli yüzeylerdeki katman izlerini azaltmak için katman yüksekliğini parça boyunca otomatik değiştirme tekniği.
* **Adım Motoru İzi (Aliasing):** Yazıcı motorlarının hareket hassasiyeti sınırının baskının dış yüzeyinde tırtık veya basamak izi olarak görünmesi.
* **Destek Engelleyici Model (Anti-overhang mesh):** Üst üste bindiği havada kalan eğimlere (sarkmalara) destek atılmasını engelleyen yardımcı model. "Support blocker" ile aynı anlama gelir.
* **Basılmış Plastik Şeridi (Bead):** Nozuldan çıkıp tablaya veya bir önceki katmana serildikten sonra katılaşmış tek bir plastik çizgisi. Genellikle teknik incelemelerde eriyip serilmiş şeridin gerçek kesit şeklini anlatırken kullanılır; "Line" (çizgi) terimine benzer.
* **Plastik Topağı / Sivilce (Blob):** Baskının dış yüzeyinde fazladan birikip kalmış ufak plastik noktası.
* **Bowden Borusu (Bowden tube):** Filamenti itici motordan sıcak uca (hot end) kadar yönlendiren içi boş, esnek PTFE boru.
* **Köprüleme / Boşluktan Atlama (Bridging):** Altında hiçbir destek olmadan, iki dayanak noktası arasında havadan düz çizgiler gererek baskı alma tekniği. Cura bu bölgelerde hız ve akış ayarlarını değiştirir, ayrıca çizgi yönünü köprü kuracak şekilde ayarlar.
* **Tutunma Kenarlığı (Brim):** Baskının tabana yapışmasını güçlendirmek için ilk katmanda parçanın etrafına bitişik olarak basılan ince plastik kenarlık. Etek çizgisi (Skirt) gibi akışı başlatır ama parçaya yapışık olduğu için köşelerin kalkmasını (warping) önler.
* **Baskı Tablası (Build plate):** Parçanın üzerine basıldığı yüzey. Baskının daha iyi tutunması için çoğu yazıcıda ısıtmalı tabla kullanılır.
* **Baskı Hacmi (Build volume):** Yazıcının hareket edip plastik basabildiği toplam üç boyutlu alan.
* **Çizgi Bitmeden Akışı Erken Kesme (Coasting):** Bir çizginin son ufak kısmını %0 akışla geçerek nozul içinde biriken fazla basıncı boşaltma ve birleşim noktasında topaklanmayı önleme tekniği.
* **Parça İçinden Gezme (Combing):** Boşta hareket ederken dış duvarların üzerinden geçmekten kaçınarak baskının dış yüzeyinde yanık veya sürtme izi kalmasını önleyen hareket tekniği.
* **Koordinat Başlangıcı (Coordinate origin):** Yazıcıya [0, 0, 0] konumuna git komutu verildiğinde nozulun tabla üzerinde durduğu sıfır noktası.
* **CuraEngine:** Cura'nın arka planda asıl dilimleme işini yapan motoru. 3D modelleri yazıcının anlayacağı G-code komutlarına dönüştürür.
* **Ayar Değiştirici Model (Cutting mesh):** Tablaya konan ama kendisi basılmayan; başka bir modelle kesiştiği bölgedeki baskı ayarlarını veya kullanılacak nozulu değiştirmeye yarayan yardımcı model.
* **Yasaklı Alan (Disallowed area):** Baskı tablasında model yerleştirmene izin verilmeyen bölgeler. Örneğin tabla mandallarına çarpma riski olan kenarlar, temizleme kulesi alanı ya da yardımcı eklentilerin baskı hacmi dışına taşacağı yerler.
* **Rüzgar Koruma Duvarı (Draft shield):** Ortam sıcaklığını sabit tutup hava akımının baskıyı yamultmasını önlemek için parçanın etrafına örülen ince koruyucu duvar.
* **İlk Katmanın Tabana Yayılması / Fil Ayağı (Elephant's foot):** Baskının en alt kenarlarının tablaya fazla ezilmesi veya sıcaklıktan dolayı olması gerekenden biraz daha geniş çıkması sorunu.
* **Ekstrüder / Baskı Kafası Grubu (Extruder):** Filamenti iten motor mekanizması, varsa Bowden borusu, ısıtma bölgesi, sıcak uç (hot end) ve nozulun tamamı. Bazı yazıcılarda birden fazla ekstrüder bulunur. "Extruder train" teriminin kısa adıdır.
* **Ekstrüder Geçişi (Extruder switch):** Çoklu baskı kafasına sahip yazıcılarda aktif olan ekstrüderin bırakılıp diğerine geçilmesi işlemi.
* **Filament İletim Hattı (Extruder train):** İtici motor, varsa Bowden borusu, ısıtma bölgesi, sıcak uç ve nozulun oluşturduğu bütün sistem.
* **Filament Akışı / Plastik Basma (Extrusion):** Filamenti itici sistemden geçirip eriterek nozul ucundan dışarı basma işlemi.
* **Üçgen Yüzey (Face):** 3D modelin düz yüzeylerinden her biri. Cura yalnızca üçgenlerden oluşan 3D modelleri işleyebildiği için her yüzey bir üçgendir.
* **Parça Soğutma Fanı (Fan):** Yazıcının genel fanları değil, doğrudan baskı kafasına takılı olup nozuldan çıkan taze plastiği anında soğutan fan veya fanlar.
* **FDM Baskı (FDM printing):** Plastiği eritip çizgiler halinde üst üste dizerek parça üretme yöntemi (Fused Deposition Modelling). Cura yalnızca bu yöntemi destekler. "FFF printing" ile aynı anlamdadır.
* **Filament İtici (Feeder):** Filamenti makaradan çekip baskı hattına iten motor ve dişli mekanizması.
* **Besleme Hızı (Feedrate):** Filamentin itici sistem tarafından baskı hattına ne hızla sürüldüğü.
* **FFF Baskı (FFF printing):** Plastiği eritip çizgiler halinde üst üste dizerek parça üretme yöntemi (Fused Filament Fabrication). Cura yalnızca bu yöntemi destekler. "FDM printing" ile aynı anlamdadır.
* **Filament:** 3D yazıcıya makaradan beslenen ip şeklindeki plastik hammadde. Nozuldan eriyip çıktıktan sonra artık filament değil, basılmış malzeme olarak anılır.
* **Akış Oranı (Flow):** Normal plastik basma miktarına göre uygulanan oran. %100'ün üzerindeki değerler teorik olarak o alana sığacağından fazla plastik iter, %100'ün altındaki değerler ise eksik plastik bırakır.
* **Hareket Mekanizması / Köprü (Gantry):** Baskı kafasını baskı alanı içinde sağa-sola ve yukarı-aşağı taşıyan mekanik iskelet.
* **Küçük Boşluk Doldurma (Gap filling):** Duvarlar arasında kalan çok dar boşlukları minik çizgi parçaları basarak doldurma tekniği.
* **Kademeli İç Dolgu (Gradual infill):** Alt katmanlarda dolguyu seyrek tutup, üst yüzeye yaklaştıkça üstteki kapak katmanlarını iyi taşıyabilmesi için dolgu sıklığını artırma tekniği. Hem parça içi dolguda hem de destek yapılarında kullanılabilir.
* **Sertlik (Hardness):** Basılmış parçanın bükülmeye, esnemeye veya sivri bir darbeyle delinmeye karşı gösterdiği direnç.
* **Isıtıcı Fişek (Heater):** Filamenti baskı sıcaklığına kadar ısıtan ısıtıcı eleman.
* **Isıtma Bölgesi (Heat zone):** Filamentin nozula doğru ilerlerken ısındığı kısım. Girişinde oda sıcaklığındayken ucuna vardığında erime sıcaklığına ulaşır.
* **Zıplama (Hop):** Boşta hareket ederken nozulun baskıya sürtmemesi için kafayı hafifçe yukarı (+Z) kaldırma hareketi. "Z hop" ile aynı anlama gelir.
* **Sıcak Uç (Hot end):** İçinde nozul, ısıtıcı fişek ve sıcaklık sensörünü barındıran sıcak metal veya seramik blok.
* **İç Dolgu (Infill):** Parçanın içine örülen kafes yapısı. Üst yüzeyi alttan taşır ve parçaya ekstra sağlamlık kazandırır.
* **İç Dolgu Değiştirici Model (Infill mesh):** Ayar değiştirici modele (Cutting mesh) benzer, ancak yalnızca başka bir modelin iç dolgu bölgesiyle kesiştiği yerlerde dolgu ayarlarını değiştirir.
* **İç Duvarlar (Inner walls):** En dıştaki duvar hariç içeride kalan tüm duvar sıraları. Bir parçanın her katmanında tek bir dış duvar bulunur ama birden fazla iç duvar olabilir.
* **İçeri Daraltma (Inset):** Çokgen bir sınır hattını kendi çevresinden belirli bir mesafe içeri çekerek daha dar bir şekil elde etme işlemi. Negatif değer verildiğinde dışarı doğru genişletme ("Offset") olur.
* **Üst Yüzeyi Sıcak Nozulla Ütüleme (Ironing):** En üst yüzey basıldıktan sonra nozulun çok az veya hiç plastik vermeden yüzeyi tekrar tarayıp pürüzsüzleştirmesi tekniği.
* **Köşe Dönüş Sertliği (Jerk):** Her hareket başlangıcında veya köşe dönüşlerinde hızda izin verilen anlık değişim sınırı. Fizik bilimindeki "jerk" kavramıyla aynı değildir.
* **Katman (Layer):** 3D baskıyı oluşturan ince plastik dilimlerinden her biri. Belirli kalınlıktaki bu 2 boyutlu kesitler üst üste yığılarak 3 boyutlu parçayı oluşturur.
* **Katman Kayması (Layer shift):** Baskı sırasında bir katmanın yatayda istenmeden yana kayması ve devamındaki tüm üst katmanların da kayık basılması hatası.
* **Katman Ayrılması / Çatlama (Layer split):** Katmanların birbirine yeterince kaynamayıp baskı sırasında veya sonrasında aralarının yarılıp açılması sorunu.
* **Çizgi (Line):** Nozul tarafından basılıp yerleştirilmiş tek bir plastik şeridi. Cura hesaplamalarında çizgileri belirli bir genişliği, kalınlığı (katman yüksekliği) ve uzunluğu olan dikdörtgen bloklar gibi modeller. "Bead" terimine benzer.
* **Doğru Parçası (Line segment):** 3D baskıdaki "çizgi" (line) terimiyle karışmaması için Cura'da sınırlı uzunluktaki düz geometrik çizgileri anlatırken kullanılan ifade.
* **Malzeme (Material):** Baskının üretildiği hammadde. FFF baskıda genellikle ısıtılınca yumuşayan termoplastikler kullanılır.
* **Üçgen Ağ Modeli (Mesh):** Bir 3D modeli oluşturan üçgenler bütünü. Bazen "object" veya "model" yerine kullanılsa da genelde yazdırılacak nesneden çok işlenecek 3D veri yapısını ifade eder.
* **Model (Model):** Dilimleme öncesinde Cura'nın 3D sahnesine yüklenen 3 boyutlu parça. "Object" ile aynı anlamdadır.
* **Nozul / Baskı Ucu (Nozzle):** Eriyen plastiğin baskı kafasından dışarı aktığı ince metal uç.
* **Nesne (Object):** Dilimleme öncesinde Cura'nın 3D sahnesine yüklenen 3 boyutlu parça. "Model" ile aynı anlamdadır.
* **Dışarı Genişletme (Offset):** Çokgen bir sınır hattını kendi çevresinden belirli bir mesafe dışarı iterek daha geniş bir şekil elde etme işlemi. Negatif değer verildiğinde içeri doğru daraltma ("Inset") olur.
* **Tek Tek Basma Modu (One-at-a-time mode):** Tablada birden fazla parça varken normaldeki gibi hepsini katman katman aynı anda yükseltmek yerine, önce bir parçayı tamamen bitirip sonra diğerine geçme modu.
* **Sızıntı Koruma Duvarı (Ooze shield):** Boşta hareket sırasında nozuldan sızan fazla plastiği yakalayıp asıl parçanın dışına bulaşmasını engellemek için modelin etrafına örülen koruyucu ince duvar.
* **Nozuldan Akıntı / Sızma (Oozing):** Plastik basılmaması gereken anlarda nozul ucundan kendiliğinden malzeme sızması. Genellikle boşta geçiş yolları boyunca ince iplikler bırakır.
* **En Dış Duvar (Outer wall):** Parçanın dışarıdan görünen en dış duvar sırası. Her katmanda her ayrı parça için yalnızca bir tane en dış duvar bulunur.
* **Fazla Akış (Overextrusion):** Ayrılan alana sığacağından fazla plastik basılması; bu durum plastiğin taşmasına ve yüzeyde pütürlere yol açar.
* **Havada Kalan Eğim / Sarkma (Overhang):** Altındaki katmanlar tarafından tam olarak desteklenmeyen çıkıntılı kısımlar. Eğim çok fazlaysa düzgün baskı için destek (support) veya köprüleme (bridging) gerekir.
* **Nozul İçi Fazla Basınç (Overpressure):** Baskı sırasında plastiğin kesintisiz akması için nozul haznesinin yüksek basınç altında tutulması durumu.
* **Kafayı Kenara Park Etme (Parking):** Katmanın soğumasına zaman tanımak için nozulu baskıdan uzaklaştırıp kısa süre bekletme işlemi.
* **Katman Parçası (Part):** Tek bir katmandaki kesintisiz kapalı şekil (çokgen). Tek bir 3D model, dilimlendiğinde bazı katmanlarda birden fazla ayrı parçaya bölünebilir.
* **Dolgu Deseni (Pattern):** Bir alanı (genellikle %100 olmayan bir yoğunlukla) plastikle doldurma şekli. Cura çizgi, ızgara, eş merkezli, piramit gibi birçok desen seçeneği sunar.
* **Üst Yüzeyde Kabarma / Çökme İzi (Pillowing):** Üst yüzey katmanlarının, alttaki iç dolgu çizgilerinin arasındaki boşluklarda şişmesi, kabarması veya delinmesi hatası.
* **Çokgen (Polygon):** Araları düz çizgilerle birleşen noktalardan oluşan 2 boyutlu kapalı şekil.
* **Akış Başlatma Topağı (Prime blob):** Baskı başlamadan önce nozul ucunu temizleyip akışı oturtmak için tabla kenarına bırakılan ufak plastik topağı.
* **Temizleme Kulesi (Prime tower):** Çoklu nozul kullanılan baskılarda, beklemede kalmış nozulu asıl parçaya zarar vermeden yeniden basınçlandırıp temizlemek için modelin yanına basılan yardımcı kule.
* **Akışı Hazırlama (Priming):** Baskı başında ya da nozul değişiminden sonra filamentin uca tam oturması ve haznenin doğru basınca ulaşması için bir miktar plastiği boşa akıtma işlemi.
* **Plastik Boşaltma (Purging):** İstenmeyen plastiği atık olarak dışarı akıtma işlemi. Genellikle akışı hazırlama ("priming") sırasında yapılır.
* **Alt Taban (Raft):** Tablaya tutunmayı artırmak için asıl modelin altına basılan, baskı bittikten sonra sökülüp atılan kalın ve geniş plastik altlık. Geniş yüzeyi ve kalın çizgileri sayesinde iyi yapışır ve tabladaki ufak eğrilikleri telafi eder.
* **Geri Çekme (Retraction):** Boşta hareket ederken ipliklenmeyi önlemek için itici motorla filamenti nozul haznesinden hafifçe geriye çekme işlemi.
* **Yüzeyde Dalgalanma / Eko İzi (Ringing):** Keskin köşelerden çok hızlı dönüldüğünde mekanik titreşim veya dengesiz akış nedeniyle yüzeyde oluşan dalga dalga yankı izi.
* **Nozul Sürtme İzi (Scar):** Nozulun hareket ederken önceden basılmış plastiğin üzerinden geçip yüzeyi hafifçe eriterek bıraktığı iz.
* **Katman Birleşim İzi / Dikiş İzi (Seam):** Kapalı bir duvar çizgisinin başlayıp bittiği nokta. Parça üzerinde genellikle çizgi veya nokta izi olarak göründüğü için göze batmayan bir köşeye gizlemek istenir.
* **Dış Çeper (Shell):** Parçanın yan duvarları ile üst ve alt yüzeylerinin tamamına verilen ad.
* **Üst ve Alt Yüzey (Skin):** Baskının en alt ve en üst kapak kısımları. Her zaman %100 dolu basılır ve genelde düz çizgi deseni kullanılır. "Top/bottom" ile aynı anlamdadır.
* **Etek Çizgisi (Skirt):** İlk katmanda parçanın etrafına, parçaya değmeden çizilen çizgi. Hem nozulda akışı başlatır hem de baskı başlamadan tablanın düzlüğünü gözle kontrol etmeni sağlar.
* **Dilimleme (Slicing):** 3D bir modeli yazıcının basabileceği hareket komutlarına dönüştürme süreci. CuraEngine içinde bazen sadece modelin yatay kesitlerini çıkarma aşaması için de kullanılır.
* **Sarmal / Vazo Modu (Spiralise mode):** Modelin yalnızca dış duvarını tek bir kesintisiz sarmal halinde, Z eksenini sürekli ve yavaşça yükselterek basan mod. Katman birleşim izini (seam) tamamen ortadan kaldırır. Cura dışında genelde "vase mode" (vazo modu) olarak bilinir.
* **Bekleme Konumu (Stand-by):** Birden fazla ekstrüderle baskı alırken o an kullanılmayan diğer ekstrüderlerin pasif olarak beklemesi durumu.
* **Kesit Birleştirme (Stitching):** Dilimleme sürecinin bir aşaması. Üçgenlerin yatay kesitinden çıkan dağınık doğru parçalarını kapalı çokgenlere dönüştürüp katmanın içini ve dışını belirleme işlemi.
* **Dayanıklılık (Strength):** Parçanın farklı kuvvetler karşısında gösterdiği sertlik, bükülmezlik ve kırılmaya karşı direnç gibi özelliklerin genel adı.
* **İpliklenme (Stringing):** Nozul boşta hareket ederken içinden plastik sızması sonucu iki parça arasında oluşan ince örümcek ağı gibi plastik telleri. Daha hafif hallerde tel yerine ufak topaklar ("blob") oluşur.
* **Destek (Support):** Havada kalan çıkıntıların aşağı düşmemesi veya sallanmaması için baskı sırasında altlarına örülen, baskı bittikten sonra kırılıp atılan yardımcı yapı.
* **Destek Engelleyici (Support blocker):** Kesiştiği havada kalan bölgelere destek üretilmesini engelleyen yardımcı model. "Anti-overhang mesh" ile aynı anlamdadır.
* **Destek Tabanı (Support floor):** Desteğin doğrudan modelin üzerine oturduğu alt temas yüzeyi. İstenirse farklı ayarlarla basılabilir. Tabla üzerine oturan desteklerde destek tabanı oluşturulmaz.
* **Destek İç Dolgusu (Support infill):** Desteğin ana gövdesini oluşturan yapı. Destek arayüzü (support interface) kapalıysa tüm destek sadece bu yapıdan oluşur.
* **Destek Arayüzü (Support interface):** Modelin desteğe oturduğu üst kısım (destek çatısı) ile desteğin modele oturduğu alt kısmın (destek tabanı) ortak adı. Tablaya basılan destek altlarında arayüz kullanılmaz.
* **Özel Destek Modeli (Support mesh):** Normal parça gibi basılmak yerine tamamen destek yapısıyla doldurulan yardımcı model. Desteklerin şeklini kendin belirlemek istediğinde kullanılır.
* **Destek Çatısı (Support roof):** Modelin doğrudan üzerine oturduğu desteğin en üst yüzeyi. Yüzey kalitesini artırmak ve kolay sökmek için farklı ayarlarla basılabilir.
* **Destek Kuleleri (Support towers):** Parçanın çok ince veya ufak kısımlarını tutmak için kullanılan yöntem. Devrilmemesi için tabanı geniş başlar ve yukarı çıktıkça incelerek destekleyeceği noktaya ulaşır.
* **Termoplastik (Thermoplastic):** Isıtıldığında yumuşayıp eriyen, soğuyunca tekrar sertleşen plastik türü. FFF 3D yazıcılarda yalnızca termoplastikler basılabilir.
* **Dikey Kalınlık (Thickness):** Herhangi bir yapının dikey yöndeki (Z ekseni) ölçüsü. Yataydaki ölçü için "width" (genişlik) kullanılır.
* **Üst ve Alt Yüzey (Top/bottom):** Baskının en alt ve en üst kapak kısımları. Her zaman %100 dolu basılır ve genelde düz çizgi deseni kullanılır. "Skin" ile aynı anlamdadır.
* **En Üst Yüzey (Top surface):** Üst kapağın en tepedeki son katmanı (nadiren 1 katmandan fazladır). Baskı süresini çok uzatmadan en iyi görünümü almak için bu katmana özel ayrı ayarlar verilebilir.
* **Basamak İzi / Yükselti Haritası Etkisi (Topography):** Neredeyse düz veya hafif eğimli yüzeylerde, katman yüksekliği sınırından dolayı coğrafi haritalardaki eş yükselti eğrileri gibi halka halka basamakların görünmesi.
* **Tokluk / Kırılma Direnci (Toughness):** Parçanın kalıcı olarak şekil değiştirmeye karşı dayanma gücü.
* **Duvar Geçişi (Transition of walls):** Parçanın kalınlaşan veya incelen yerlerinde farklı duvar sayılarının bir araya geldiği geçiş bölgesi.
* **Boşta Hareket (Travel move):** Nozulun plastik basmadan bir noktadan başka bir noktaya gitmesi.
* **Eksik Akış (Underextrusion):** Alanı tam doldurmaya veya sağlam, kesintisiz çizgiler oluşturmaya yetmeyecek kadar az plastik basılması sorunu.
* **Nozul İçi Negatif Basınç (Underpressure):** Geri çekme (retraction) yapıldığında plastiğin sızmasını önlemek için nozul haznesinin içe doğru vakumlanması durumu.
* **Vazo Modu (Vase mode):** Modelin yalnızca dış duvarını tek bir kesintisiz sarmal halinde, Z eksenini yavaşça yükselterek basan ve dikiş izini yok eden mod. Cura bunu her zaman "spiralise mode" olarak adlandırır.
* **Dış Duvarlar (Walls):** Baskının yan yüzlerini oluşturan ve modelin etrafını yatay olarak saran çizgiler.
* **Köşe Kalkması / Çarpılma (Warping):** Baskıdaki plastiğin soğurken çekmesi veya iç gerilmeler nedeniyle henüz tam sertleşmeden bükülüp tabladan kalkması.
* **Yatay Genişlik (Width):** Bir yapının yatay düzlemdeki (X/Y ekseni) ölçüsü. Dikeydeki ölçü için "thickness" (kalınlık) kullanılır.
* **Nokta Sıralama Yönü (Winding order):** Bir çokgeni oluşturan noktaların saat yönünde mi yoksa saat yönünün tersinde mi sıralandığı. Cura'da saat yönünün tersi dolu bir şekli, saat yönü ise deliği ifade eder; bu yüzden 3D modellerin dıştan bakıldığında saat yönünün tersine sıralanmış üçgenlere sahip olması gerekir.
* **Nozul Silme (Wiping):** Nozul ucunda sarkan sızıntı plastiğini baskının dışına bulaştırmamak için nozulu bilinçli olarak önceden basılmış bir yerin üzerinden geçirip temizleme tekniği.
* **Tel Kafes Baskı (Wire printing):** Modeli katmanlar halinde doldurmak yerine sadece dış çerçevesini tel örgü şeklinde basma yöntemi. Oldukça deneysel bir özelliktir.
* **Z Dikiş İzi (Z seam):** Nozulun bir katmandan diğerine geçtiği noktada dış duvarda görülen birleşim izi. Genellikle sadece "seam" yerine yanlışlıkla bu adla anılır.
* **Z Zıplaması (Z hop):** Nozulun baskının üzerinden geçerken sürtmemesi için hafifçe yukarı (+Z) kalkarak hareket etmesi tekniği. "Hop" ile aynı anlamdadır.
