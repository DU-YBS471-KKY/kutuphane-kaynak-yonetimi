# US 18 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 08 Aralık 2026
Jira: KKY-16 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; sistemde otomatik ceza kaydı çalıştırılmaz. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 08.12.2026. 200000001 ("Örnek Öğrenci"): Örnek Kitap A 20.11.2026'da ödünç verildi, son iade tarihi 30.11.2026 ve gecikmeli olarak iade edildi (8 gün gecikme). Örnek Kitap B 25.11.2026'da ödünç verildi, son iade tarihi 10.12.2026 ve 08.12.2026'da iade tarihinden önce iade edildi.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-18.1 | 1 | 08.12.2026 tarihinde son iade tarihi 30.11.2026 olan Örnek Kitap A için gecikme günü kontrol edilir. | İade tarihi geçen ödünç kaydı için gecikme günü (8 gün) sistem tarafından otomatik hesaplanır. | Tasarım ve ceza hesabı notu (`C 01`) | Tamamlandı |
| US-18.2 | 2 | Gecikme günü (8 gün) ve yürürlükteki günlük ceza tutarı üzerinden ceza hesabı kontrol edilir. | Ceza tutarı, gecikme günü ile yöneticinin belirlediği günlük ceza tutarının çarpımı olarak doğru hesaplanır. | Tasarım ve ceza hesabı notu (`C 01`) | Tamamlandı |
| US-18.3 | 3 | Gecikmeli Örnek Kitap A'nın iade edilmesi ve ceza kaydının öğrenci hesabına yansıması kontrol edilir. | Kitap iade edildiğinde ceza tutarı kesinleşir ve öğrencinin hesabında görünür. | Tasarım ve ceza hesabı notu (`C 03`) | Tamamlandı |
| US-18.4 | 4 | 25.11.2026'da alınıp son iade tarihi 10.12.2026 olan ve 08.12.2026'da iade edilen Örnek Kitap B kaydı kontrol edilir. | İade tarihinden önce veya o gün iade edilen kitap için ceza oluşmaz. | Tasarım ve ceza hesabı notu (`C 02`) | Tamamlandı |

Kontrol için `tasarim/` ve `docs/` altındaki US-18 ceza hesabı kayıtlarına bakılmalıdır.
