İnce Duvarları Bas (Print Thin Walls)
====
Normalde Cura, <!--if cura_version<5.0:[Dış Duvar Çizgi Kalınlığı](../resolution/wall_line_width_0.md)--><!--if cura_version>=5.0-->[Minimum Tek Duvar Çizgi Kalınlığı](min_odd_wall_line_width.md)<!--endif--> değerinden daha ince kalan duvarları "basılamayacak kadar küçük" sayıp baskıdan çıkarır.

Bu ayarı açtığında Cura o ince kısımları yine de basmaya çalışır. Ölçü tam birebir tutmaz<!--if cura_version<5.0: ve biraz dağınık görünebilir-->, ama en azından modeldeki şekil kaybolmadan ortaya çıkar.

![Bazı ince detaylar basılamayacak kadar dar olduğu için atlanmış](../../../articles/images/fill_outline_gaps_disabled.png)
![Bu ayar açıldığında ince kısımlar da baskıya dahil edilmiş](../../../articles/images/fill_outline_gaps_enabled.png)

<!--if cura_version<5.0:
* **Görünüm ve süre:** İnce yerler çok dar çizgilerle veya yan yana birleştirilmiş parçalarla basılır. Çoğu zaman işe yarar ama bazen yazıcı minik zikzaklar çizmeye başlar, bu da baskı süresini ciddi oranda uzatabilir.
* **Daha temiz bir alternatif:** Bu ayarı açmadan önce dış duvar çizgi kalınlığını çok az düşürmeyi deneyebilirsin. Parçan tek çizgi genişliğinden sadece birazcık inceyse, çizgi kalınlığını azaltmak ince yerlerin normal şekilde basılmasını sağlar. Tabii çizgi kalınlığını fazla düşürürsen filament akışı düzensizleşir ve eksik plastik basma sorunu çıkar.
-->
<!--if cura_version>=5.0-->
* **Nasıl basar?** İnce yerler çok dar tek bir duvar çizgisiyle basılır. Ancak aşırı ince çizgiler düzgün akmayabileceği için [Minimum İnce Duvar Çizgi Kalınlığı](min_bead_width.md) ayarı alt sınır koyar; parça bundan inceyse bile çizgi bu alt sınırdan daha ince basılmaz. Modelin sınırlarından biraz taşsa da baskının yarım kalmamasını sağlar. [Minimum Detay Boyutu](min_feature_size.md) değerinden küçük kalan detaylar ise hiç basılmaz.
<!--endif-->

**Not: Bu ayar sadece yatay düzlemdeki (X-Y) ince detayları kurtarır. Dikey yönde (Z ekseninde) incelen yerler için [Dilimleme Toleransı](../experimental/slicing_tolerance.md) ayarına bakabilir veya katman yüksekliğini düşürebilirsin.**
