Dikiş İzi Köşe Tercihi (Seam Corner Preference)
====
Katman birleşim izinin (dikiş izinin) modeldeki köşelere göre nereye saklanacağını veya yerleştirileceğini ayarlamanızı sağlar.

Genelde iki seçenek öne çıkar: İzi içe bükük bir köşeye saklayıp gözden gizlemek ya da baskı bittikten sonra bıçak ve zımparayla kolayca temizlemek için dışarı bakan sivri bir köşeye toplamak.

* **Yok (None):** Köşeler özellikle tercih edilmez. Dikiş izi doğrudan [Z Dikiş İzi Hizalama](z_seam_type.md) ayarındaki kurala en uygun noktaya konur.
* **Dikiş İzini Gizle (Hide Seam):** İzi içe bakan bir köşeye saklamaya öncelik verir. Z Dikiş İzi Hizalama ayarı "En Keskin Köşe" seçiliyse daima en derin iç köşe kullanılır; "En Kısa" seçiliyse nozulun duvar sırasına başladığı yere yakın bir iç köşe seçilir.
* **Dikiş İzini Açığa Çıkar (Expose Seam):** İzi dışa bakan sivri bir köşeye koyar. "En Keskin Köşe" modunda en sivri dış köşeyi, "En Kısa" modunda ise nozulun bulunduğu yere yakın bir dış köşeyi seçer.
* **Gizle veya Açığa Çıkar (Hide or Expose Seam):** Düz duvar ortasında iz kalmasın diye, iç veya dış köşe fark etmeksizin mutlaka keskin bir köşe seçer.<!--if cura_version >= 4.2 -->
* **Akıllı Gizleme (Smart Hiding):** İzi yine keskin bir köşeye koyar ama duvar sırasında iç köşe varsa önceliği ona verir. Modelde hiç iç köşe yoksa dış köşeyi seçer.<!--endif-->
