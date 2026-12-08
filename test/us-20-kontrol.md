# US 20 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 08 Aralık 2026
Jira: KKY-18 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek rapor sorgusu veya canlı veri çekimi yapılmaz. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 08.12.2026. Yöneticilik rolüyle rapor ekranı açılıp ay ve yıl seçildiğinde ("Örnek Kitap A": 15 ödünç), ("Örnek Kitap B": 8 ödünç) listelenir; Aralık 2026 seçildiğinde ilgili ayda ödünç kaydı olmadığı varsayılır.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-20.1 | 1 | "Admin" rolüyle rapor ekranı açılır ve ay/yıl seçilerek rapor görüntülenir. | Yalnızca "Admin" rolü erişebilir; "Öğrenci" ve "Kütüphane Görevlisi" engellenir ve seçilen ay/yıla göre rapor görüntülenebilir. | Tasarım ve rapor akışı (`R 01`) | Devam Ediyor |
| US-20.2 | 2 | Kasım 2026 seçilerek oluşturulan raporda kayıtların sıralanması ve sütunları kontrol edilir. | En çok ödünç alınan kitaplar ödünç sayısına göre azalan sırada listelenir; her satırda kitap adı, yazar ve toplam ödünç sayısı görünür. | Tasarım ve rapor akışı (`R 01`) | Devam Ediyor |
| US-20.3 | 3 | Kayıt bulunmayan Aralık 2026 seçilerek rapor oluşumu durumu kontrol edilir. | Seçilen ay ve yıl aralığında ödünç işlemi yoksa tablo yerine standart olarak "Bu ay için kayıt bulunamadı" mesajı gösterilir. | Tasarım ve rapor akışı (`R 02`) | Devam Ediyor |
