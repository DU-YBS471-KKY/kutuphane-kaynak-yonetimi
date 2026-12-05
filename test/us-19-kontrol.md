# US 19 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 05 Aralık 2026
Jira: KKY-17 | Sprint 4

Senaryoları kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırladım. Bu bir belge kontrolüdür; gerçek tahsilat veya makbuz kaydı düşülmez. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 05.12.2026. 200000001 ("Örnek Öğrenci"): Örnek Kitap A için açık ceza kaydı bulunuyor; görevli tahsilat işlemini tamamlayıp makbuz kaydı oluşturur. 200000002 ("Örnek Öğrenci 2"): ödenmemiş ceza kaydı dururken yeni ödünç işlemi denemesi kontrol edilir.

| Kod | Kriter | Kontrol girdisi ve adım | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| KS-19-01 | 1 | Görevli, 200000001 numaralı öğrencinin açık ceza borcunu açar ve tahsilat işlemini kaydeder. | Açık ceza "Ödendi" durumuna geçer; makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydı oluşur. | Tasarım ve makbuz akışı | Tamamlandı |
| KS-19-02 | 2 | Ödenmemiş cezası bulunan 200000002 için yeni kitap ödünç verme ekranında işlem denenir. | Yeni ödünç verilmeden önce ödenmemiş ceza uyarısı görünür. | Tasarım ve ceza kuralı notu | Tamamlandı |

Kontrol için `tasarim/` altındaki US-19 ceza tahsilatı ve makbuz ekranı kayıtlarına bakılmalı.us-19-kontrol.md
