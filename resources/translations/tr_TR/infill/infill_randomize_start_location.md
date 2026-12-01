İç Dolgu Başlangıcını Rastgele Yap (Randomize Infill Start)
====
Bu ayar açıldığında, yazıcı her katmanda iç dolguyu basmaya başlayacağı noktayı sabit bir yer yerine rastgele seçer. Böylece dolgunun ilk başlangıç anındaki olası zayıf noktalar aynı hizada üst üste binmemiş olur.

İç dolgu genellikle hızlı, kalın çizgilerle veya yüksek katman kalınlığıyla basıldığı için nozul filament akışını bir anda hızlandırmak zorunda kalır. Plastik akışı anında yetişemediği için çizginin ilk başlangıç noktasında kısa süreliğine eksik filament basımı yaşanabilir.

* **Ayar kapalıyken:** Yazıcı boşta gezme süresini kısaltmak için her katmanda nozula en yakın iç dolgu çizgisinden başlar. Bu zayıf başlangıç noktaları her katmanda aynı yerde üst üste binerse parça zorlandığında tam o noktadan kırılmaya meyilli hale gelir.
* **Ayar açıldığında:** Başlangıç noktaları farklı yerlere dağıtıldığı için tek bir zayıf halka kalmaz ve iç dolgu genel olarak daha dayanıklı olur.
* **Olumsuz yanı:** Nozulun başlangıç noktasına gitmek için yaptığı boşta gezme (travel) süresi biraz uzar ve parça içinde az da olsa akıntı/sızma (oozing) artabilir.

**Not:** Başlangıç noktaları rastgele dağıtılsa da bu işlem her seferinde aynı kurala göre çalışır; aynı modeli aynı ayarlarla tekrar dilimlersen yine aynı başlangıç noktalarını alırsın.
