# US 18 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 09 Aralık 2026
Jira: KKY-16 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek tahsilat veya harici hesap bağlantısı yoktur. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 09.12.2026. ("Örnek Öğrenci"): Örnek Kitap A için 20.11.2026'da ödünç verildi, son iade tarihi 30.11.2026 ve gecikmeli olarak iade edildi (8 gün gecikme). Örnek Kitap B için 25.11.2026'da ödünç verildi, son iade tarihi 10.12.2026 ve 09.12.2026'da iade tarihinden önce iade edildi.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-18.1 | 1 | 09.12.2026 tarihinde ("Örnek Öğrenci") için Örnek Kitap A ile gecikme günü kontrol edilir. | İade tarihi geçen her ödünç kaydı için gecikme günü (8 gün) sistem tarafından otomatik hesaplanır. | Tasarım ve ceza hesabı (`C 01`) | Bekliyor |
| US-18.2 | 2 | Gecikme günü (8 gün) ve yöneticinin belirlediği günlük ceza tutarı üzerinden ceza tutarı kontrol edilir. | Ceza tutarı, gecikme günü ile yöneticinin belirlediği günlük ceza tutarının çarpımı olarak doğru hesaplanır. | Tasarım ve ceza hesabı (`C 01`) | Bekliyor |
| US-18.3 | 3 | Kitap iade edildiğinde ceza tutarının kesinleşme durumu ve öğrenci hesabında görünme durumu kontrol edilir. | Kitap iade edildiğinde ceza tutarı kesinleşir ve öğrencinin hesabında görünür. | Tasarım ve ceza hesabı (`C 03`) | Bekliyor |
| US-18.4 | 4 | 25.11.2026'da ödünç alınan ve 09.12.2026'da iade edilen Örnek Kitap B için hesap kontrol edilir. | İade tarihinden önce veya o gün iade edilen kitap için ceza oluşmaz ve ceza tutarı `"0"` olarak üretilir. | Tasarım ve ceza hesabı (`C 02`) | Bekliyor |
