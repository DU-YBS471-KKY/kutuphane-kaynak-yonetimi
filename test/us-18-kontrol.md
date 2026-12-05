# US 18 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 05 Aralık 2026
Jira: KKY-16 | Sprint 4

Senaryoları kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırladım. Bu bir belge kontrolüdür; sistemde otomatik ceza kaydı çalıştırılmaz. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 05.12.2026. 200000001 ("Örnek Öğrenci"): Örnek Kitap A 15.11.2026'da ödünç verilmiş, son iade tarihi 30.11.2026 ve kitap henüz iade edilmemiş (5 gün gecikme). Örnek Kitap B 20.11.2026'da ödünç verilmiş, 04.12.2026'da zamanında iade edilmiş. Dolaylı kitap kaydı olarak öğrencinin kendi adına doğrudan kayıtlı olmayan bir işlem senaryoda ayrıca ele alınır.

| Kod | Kriter | Kontrol girdisi ve adım | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| KS-18-01 | 1 | 05.12.2026 tarihinde son iade tarihi 30.11.2026 olan Örnek Kitap A için ceza hesabı kontrol edilir; öğrencinin doğrudan kendi adına kayıtlı olmayan dolaylı kitap ödünç/iade kayıtları da incelenir. | Gecikme süresi ve günlük ceza tutarı doğru hesaplanır; kendi adına doğrudan kayıtlı olmayan dolaylı kitap kayıtları bu hesaba dahil edilmez. | Tasarım ve ceza hesabı notu | Tamamlandı |
| KS-18-02 | 2 | 20.11.2026'da alınıp 04.12.2026'da iade edilen Örnek Kitap B kaydı incelenir. | Süresinde iade edildiği için gecikme cezası oluşmaz. | Tasarım ve ceza hesabı notu |Tamamlandı|
| KS-18-03 | 3 | İade edilmiş ve ödenmiş/kapanmış ya da iade tutarı sıfır olan kayıtlar kontrol edilir. | Ceza tutarı netleşir; iade tutarı sıfır olan veya kapalı kayıtlarda bakiye borç görünmez. | Tasarım ve ceza hesabı notu | Tamamlandı|

Kontrol için `tasarim/` ve `docs/` altındaki US-18 ceza hesabı kayıtlarına bakılmalı.
