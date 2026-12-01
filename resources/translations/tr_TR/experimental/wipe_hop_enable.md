Temizleme Sırasında Z Kaldırma (Wipe Z Hop)
====
Nozul temizleme işlemine gidip gelirken yazıcı kafasının yukarı kaldırılmasını normal [Z kaldırma](../travel/retraction_hop_enabled.md) ayarından bağımsız olarak açıp kapatır.

* **Açınca (parça devrilmesini önler):** Temizleme işlemi baskı alanının kenarına kadar iki uzun boş hareket içerir. Kafa bu uzun yolda çok hızlanacağı için basılmış parçalara çarpıp onları devirme ihtimali artar; normal baskıda Z kaldırma kapalı olsa bile burada açmak parçaları korur.
* **Her durumda uygulanır:** Normal baskıda [sadece parça üstünden geçerken Z kaldırma](../travel/retraction_hop_only_when_collides.md) açık olsa ya da arada hiç basılmış parça bulunmasa bile, bu ayar açıkken temizlik hareketinde kafa mutlaka yukarı kalkar.
