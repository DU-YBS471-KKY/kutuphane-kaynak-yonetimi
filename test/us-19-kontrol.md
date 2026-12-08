# US 19 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 08 Aralık 2026
Jira: KKY-17 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek tahsilat veya harici hesap bağlantısı yoktur. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 08.12.2026. 20000001 ("Örnek Öğrenci"): Örnek Kitap A ile açık ceza kaydı bulunup görevli tahsilatı tamamlayıp makbuz kaydı oluşturuyor. 20000002 ("Örnek Öğrenci 2"): Ödenmemiş ceza durumuyla yeni ödünç isteme durumu kontrol edilir.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-19.1 | 1 | 20000001 ("Örnek Öğrenci") için tahsilat ekranı açılır ve açık/kesinleşmiş ceza kayıtları kontrol edilir. | Öğrencide bulunduğu cezalar tahsilat ekranında listelenebilir; tahsilat ve makbuz yalnızca US-18 (KKY-16) kapsamında kesinleşip açık görünen cezalar üzerinden yapılabilir. | Tasarım ve tahsilat akışı (`T 01`) | Devam Ediyor |
| US-19.2 | 2 | Tahsilat tamamlanır ve makbuz kaydı oluşturulur. | Tahsilat tamamlandığında ilgili cezanın durumu "Ödendi" olur ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydı zorunlu olarak oluşturulur. | Tasarım ve tahsilat akışı (`T 02`) | Devam Ediyor |
| US-19.3 | 3 | Ödenmemiş cezası bulunan 20000002 ("Örnek Öğrenci 2") için yeni ödünç verilmek istendiğinde sistem davranışı kontrol edilir. | Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç alınmak istendiğinde görevliye uyarı mesajı gösterilir. | Tasarım ve ceza kuralı (`T 03`) | Devam Ediyor |
