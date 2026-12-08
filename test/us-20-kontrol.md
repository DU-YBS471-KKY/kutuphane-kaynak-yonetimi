# US 20 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 08 Aralık 2026
Jira: KKY-18 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek rapor sorgusu veya canlı veri çekimi yapılmaz. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 08.12.2026. Yöneticisi rolüyle rapor ekranı açılıp ay ve yıl seçilerek Kasım 2026 seçildiğinde "Örnek Kitap A" (Yazar: "Örnek Yazar A", 12 ödünç) ve "Örnek Kitap B" (Yazar: "Örnek Yazar B", 8 ödünç) listelenir; Aralık 2026 seçildiğinde ilgili ayda ödünç kayıt olmadığı varsayılır.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-20.1 | 1 | "Admin" rolüyle rapor ekranı açılır ve ay/yıl seçilerek rapor görüntüleme kontrol edilir. | Yalnızca "Admin" rolü erişebilir ("Öğrenci" ve "Kütüphane Görevlisi" engellenir) ve seçilen ay/yıla göre rapor görüntülenir. | Tasarım ve rapor akışı (`R 01`) | Tamamlandı |
| US-20.2 | 2 | Kasım 2026 seçilerek oluşturulan raporda kayıtların sıralaması ve sütunları kontrol edilir. | En çok ödünç alınan kitaplar ödünç sayısına göre azalan sırada listelenir; her satırda kitap adı, yazar ve ödünç sayısı görünür. | Tasarım ve rapor akışı (`R 01`) | Tamamlandı |
| US-20.3 | 3 | Kayıt bulunmayan Aralık 2026 dönemi seçilerek rapor oluşturma davranışı kontrol edilir. | Seçilen ay ve yıl aralığında ödünç işlemi yoksa tablo yerine standart olarak "Bu ay için kayıt bulunamadı" mesajı gösterilir. | Tasarım ve rapor akışı (`R 02`) | Tamamlandı |

Kontrol için `tasarim/` ve `docs/` altındaki US-20 rapor ekranı kayıtlarına bakılmalıdır.
