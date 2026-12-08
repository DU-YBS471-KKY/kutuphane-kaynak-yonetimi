# US 19 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 08 Aralık 2026
Jira: KKY-17 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; sistemde otomatik ceza tahsilatı veya makbuz kaydı çalıştırılmaz. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 08.12.2026. 200000001 ("Örnek Öğrenci"): Örnek Kitap A için açık ceza kaydı bulunuyor; görevli tahsilatı tamamlayıp makbuz kaydı oluşturur. 200000002 ("Örnek Öğrenci 2"): Ödenmemiş ceza durumuyla yeni ödünç isteme durumu kontrol edilir.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-19.1 | 1 | 200000001 ("Örnek Öğrenci") için tahsilat ekranı açılır ve kesinleşmiş/açık ceza kayıtları kontrol edilir. | Öğrencinin bulunduğu cezalar tahsilat ekranında listelenir; tahsilat ve makbuz işlemi yalnızca US-18 (KKY-16) kapsamında kesinleşip açık görünen cezalar üzerinden yapılabilir. | Tasarım ve tahsilat akışı (`M 01`) | Tamamlandı |
| US-19.2 | 2 | Tahsilat onaylanır ve makbuz kaydı oluşturulur. | Tahsilat tamamlandığında ilgili cezanın durumu "Ödendi" olur; makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydı zorunlu olarak kaydedilir. | Tasarım ve tahsilat akışı (`M 02`) | Tamamlandı |
| US-19.3 | 3 | Ödenmemiş cezası bulunan 200000002 ("Örnek Öğrenci 2") için yeni ödünç verilmek istendiğinde sistem davranışı kontrol edilir. | Sistemde ödenmemiş gecikme cezası bulunan öğrenci için yeni ödünç verilmek istendiğinde görevliye uyarı mesajı gösterilir. | Tasarım ve ceza kuralı notu (`M 03`) | Tamamlandı |

Kontrol için `tasarim/` altındaki US-19 ceza tahsilatı ve makbuz akışı kayıtlarına bakılmalıdır.
