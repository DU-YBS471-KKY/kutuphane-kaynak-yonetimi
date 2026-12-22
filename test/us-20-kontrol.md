# US 20 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 08 Aralık 2026
Jira: KKY-18 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek rapor sorgusu veya canlı veri çekimi yapılmaz. Sonuç sütununda Abdülkadir Güneş’in 22 Aralık 2026 tarihli bağımsız belge kontrolü yer alır.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 08.12.2026. Yöneticilik rolüyle rapor ekranı açılıp ay ve yıl seçildiğinde ("Örnek Kitap A": 12 ödünç), ("Örnek Kitap B": 8 ödünç) listelenir; Aralık 2026 seçildiğinde ilgili ayda ödünç kaydı olmadığı varsayılır.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-20.1 | 1 | "Admin" rolüyle rapor ekranı açılır ve ay/yıl seçilerek rapor görüntülenir. | Yalnızca "Admin" rolü erişebilir; "Öğrenci" ve "Kütüphane Görevlisi" engellenir ve seçilen ay/yıla göre rapor görüntülenebilir. | Tasarım ve rapor akışı (`R 01`) | Kadir, 22 Aralık: Uyumlu. R 01’de ay ve yıl seçimi var. Ekranı yalnızca Admin açıyor, diğer iki rol engelleniyor. |
| US-20.2 | 2 | Kasım 2026 seçilerek oluşturulan raporda kayıtların sıralanması ve sütunları kontrol edilir. | En çok ödünç alınan kitaplar ödünç sayısına göre azalan sırada listelenir; her satırda kitap adı, yazar ve toplam ödünç sayısı görünür. | Tasarım ve rapor akışı (`R 01`) | Kadir, 22 Aralık: Uyumlu. R 01’de liste 12 ve 8 ödünç olarak azalan sırada. Kitap adı, yazar ve ödünç sayısı görünüyor. |
| US-20.3 | 3 | Kayıt bulunmayan Aralık 2026 seçilerek rapor oluşumu durumu kontrol edilir. | Seçilen ay ve yıl aralığında ödünç işlemi yoksa tablo yerine standart olarak "Bu ay için kayıt bulunamadı" mesajı gösterilir. | Tasarım ve rapor akışı (`R 02`) | Kadir, 22 Aralık: Uyumlu. R 02’de Aralık 2026 için tablo yerine “Bu ay için kayıt bulunamadı” mesajı çıkıyor. |

## Bağımsız kontrol kaydı

Kontrol eden: Abdülkadir Güneş, 22 Aralık 2026. 3/3 senaryo uyumlu. Kontrolü `tasarim/us-20-aylik-en-cok-okunanlar-raporu.md` dosyası üzerinden yaptım. Çalışan uygulamada test yapılmadı.

Örnek Kitap A burada 15, tasarımda 12 ödünç yazıyordu. Bu dosyadaki sayıyı tasarıma göre 12 yaptım.

US-20 Sprint 4 kapsamında değildir. PO kabulü ayrıca kaydedilecektir.
