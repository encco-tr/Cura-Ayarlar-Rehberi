İlk Katman Z Biniş Payı (Initial Layer Z Overlap)
====
Yalnızca alt taban (Raft) ile baskı alırken açılan bu ayar, modelin ilk katmanı dışındaki tüm katmanları biraz aşağı indirerek ilk katmanın alt tabana daha sıkı bastırılmasını sağlar.

![Alt taban (Raft) ölçülerini gösteren şema](../../../articles/images/raft_dimensions.svg)

Amacı, alt tabanla model arasındaki hava boşluğunu dengelemektir: modelin ilk katmanı havada bir miktar soğuduğu için alt tabana aşırı yapışıp kopmayacak hale gelir, hemen ardından ikinci katman onu aşağı bastırarak baskının yerinden oynamasını engeller.
* **Artırırsanız:** Model alt tabana daha sağlam tutunur ve baskının yerinden oynama riski azalır.
* **Çok yükseltirseniz:** Dikey eksende parça boyunda hafif bir ölçü sapması oluşabilir ve ilk katmanlarda fazla plastik birikmesi görülebilir.
* **Azaltırsanız:** Alt tabanla parça daha kolay ayrılır ancak baskı sırasında modelin alt tabandan erken kopma ihtimali artar.
