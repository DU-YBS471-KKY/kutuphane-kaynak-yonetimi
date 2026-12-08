# US 19 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 08 Aralık 2026
Jira: KKY-17 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek tahsilat veya makbuz kaydı yapılmaz. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 08.12.2026. ("Örnek Öğrenci"): Örnek Kitap A iade açık ceza kuralı tahsilat tablosu tamamlayıp makbuz oluşturur. ("Örnek Öğrenci 2"): Ödenmemiş ceza durumuyla yeni ödünç isteme durumu kontrol edilir.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-19.1 | 1 | "Örnek Öğrenci" (20000001) için tahsilat ekranı açılır ve kesinleşmiş/ödenmemiş cezalar kontrol edilir. | Öğrencinin bulunduğu cezalar tahsilat ekranında listelenir ve tahsilat yalnızca "US-18 (KKY-16)" kapsamında kesinleşip açık görünen cezalar üzerinden yapılabilir. | Tasarım ve tahsilat akışı (`M 01`) | Tamamlandı |
| US-19.2 | 2 | Tahsilat onaylandığında ceza durumu, makbuz numarası, tarih, tutar ve görevli bilgisi kontrol edilir. | Tahsilat tamamlandığında ilgili cezanın durumu "Ödendi" olur; makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydı oluşur. | Tasarım ve tahsilat akışı (`M 02`) | Tamamlandı |
| US-19.3 | 3 | Ödenmemiş cezası bulunan "Örnek Öğrenci 2" (20000002) için yeni kitap ödünç verme durumu kontrol edilir. | Ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde sistem uyarı gösterir. | Tasarım ve uyarı akışı (`M 03`) | Tamamlandı |

Kontrol için `tasarim/` ve `docs/` altındaki US-19 ceza tahsilatı ve makbuz akışı kayıtlarına bakılmalıdır.
