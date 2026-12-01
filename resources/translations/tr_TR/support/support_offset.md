Desteği Yatay Genişletme (Support Horizontal Expansion)
====
Bu ayar, oluşturulan destek yapısını yatayda her yöne doğru biraz daha genişletir.

![Modelin desteklenecek alanından daha geniş basılmış destek](../../../articles/images/support_offset.png)

Kullanım amacına göre etkileri şunlardır:
* **Desteği sağlamlaştırır:** Yüksek bir modelin küçük bir çıkıntısını tutan incecik ve uzun bir destek sütunu kolayca devrilebilir. Değeri artırdığında bu ince sütun biraz genişleyip çok daha sağlam durur.
* **Zor filamentlerde güvenliği artırır:** PVA gibi akışı zor malzemelerde desteğin tutunabileceği minimum bir taban alanı kalmasını sağlar.
* **Süre ve malzeme:** Değeri artırmak filament tüketimini ve süreyi artırır; düşürmek ise azaltır. Desteklenen alanı daraltmadan sadece desteğin gövdesini küçültmek istiyorsan [konik destek (Conical Support)](support_conical_enabled.md) özelliğine de bakabilirsin.
* **Eksi değer verirsen:** Çok ince destek sütunlarını tamamen yok edebilirsin. Zaten basılırken devrilecek veya işe yaramayacak cılız destekler yerine, o kısımları hiç bastırmamak bazen daha iyidir. Ancak modelin kalanındaki sarkma kalitesini bozmadan belirli yerleri iptal etmek için Support Blocker (Destek Engelleyici) aracını kullanmak daha temiz bir yöntemdir.
