# Akıllı Park Sensörü ve Mesafe Ölçer

Bu proje, mesafe sensöründen gelen veriye göre hem görsel hem de sesli geri bildirim veren akıllı bir mesafe ölçüm sistemidir.

## Özellikler
* **Gerçek Zamanlı Ölçüm:** HC-SR04 sensörü ile mesafe tespiti.
* **LCD Ekran:** Ölçülen mesafenin anlık görüntülenmesi.
* **Akıllı Işık Kontrolü:** Mesafe azaldıkça LED ışığının şiddeti artar.
* **Sesli Uyarı (Buzzer):** Engel yaklaştıkça buzzer daha hızlı öterek kullanıcıyı uyarır.

## Çalışma Prensibi
Sistem, ultrasonik dalgaların gidiş-dönüş süresini hesaplayarak mesafeyi bulur. Yazılımda kurulan mantık sayesinde, mesafe değeri düştükçe buzzer'ın bip sesi aralığı (delay) kısalır ve LED'e gönderilen voltaj (PWM) artırılarak uyarı şiddeti normalize edilir.
