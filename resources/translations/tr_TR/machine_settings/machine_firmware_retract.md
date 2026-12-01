Yazılım Tabanlı Geri Çekme (Firmware Retraction)
====
Normalde Cura, geri çekme (ipliklenmeyi önleme) işlemini doğrudan besleyici motorunu geri döndürecek hareket komutları yazarak yapar. Bu ayarı açtığında Cura mesafe ve hız yazmak yerine yazıcıya sadece `G10` (geri çek) ve `G11` (geri sür) komutlarını gönderir.

* **Açıksa:** Geri çekme mesafesi ve hızı tamamen yazıcının kendi yazılımı (firmware) tarafından kontrol edilir. Yazıcının mekanik yapısına göre ayarı makine üzerinden anlık değiştirebilirsin; ancak Cura baskının detaylarını bildiği halde geri çekme ayarlarına artık müdahale edemez.
* **Kapalıysa:** Geri çekme mesafesini, hızını ve zamanlamasını baskı profiline göre doğrudan Cura yönetir (çoğu kullanıcı için standart ve en pratik yöntem budur).

**Bu bir makine ayarı olduğu için normal ayar listesinde görünmez.**
