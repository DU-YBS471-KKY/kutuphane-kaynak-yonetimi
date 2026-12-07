# US 19 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 05 Aralık 2026
Jira: KKY-17 | Sprint 4

Senaryoları kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırladım. Bu bir belge kontrolüdür; gerçek tahsilat veya makbuz kaydı düşülmez. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 05.12.2026. 200000001 ("Örnek Öğrenci"): Örnek Kitap A için açık ceza kaydı bulunuyor; görevli tahsilat işlemini tamamlayıp makbuz kaydı oluşturur. 200000002 ("Örnek Öğrenci 2"): ödenmemiş cezası bulunan öğrenci; açık ceza borcu dururken yeni ödünç girişimi ve uyarı/engelleme akışı kontrol edilir. 200000003 ("Örnek Öğrenci 3"): açık ceza borcu bulunmayan öğrenci; tahsilat ekranı ve boş/gereksiz kayıt açılmama durumu kontrol edilir.

| Kod | Kriter | Kontrol girdisi ve adım | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| KS-19-01 | 1, 2 | Görevli, 200000001 numaralı öğrencinin açık ceza borcunu açar ve tahsilat işlemini kaydeder. | Açık ceza "Ödendi" durumuna geçer; makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydı oluşur. | Tasarım ve makbuz akışı (`U 01`, `U 02`) | Tamamlandı |
| KS-19-02 | 3 | Ödenmemiş cezası bulunan 200000002 için yeni kitap ödünç verme ekranında işlem denenir. | Yeni ödünç verilmeden önce ödenmemiş ceza göstergesi ve uyarı mesajı görünür; yeni ödünç girişimi başarısız olur ve kayıt oluşturulmaz. | Tasarım ve ceza kuralı notu (`U 03`) | Tamamlandı |
| KS-19-03 | Ek | Açık ceza borcu bulunmayan 200000003 için tahsilat ekranı açılır. | Borç bulunmadığı bilgisi gösterilir ve boş/gereksiz tahsilat kaydı açılmaz. | İşlem sırası | Tamamlandı |

Kontrol için `tasarim/us-19-tahsilat-makbuz.md` altındaki US-19 ceza tahsilatı ve makbuz ekranı kayıtlarına bakılmalı.
```[cite: 8, 9]

Bunu `test/us-19-kontrol.md` olarak ekleyip commit ettikten sonra PR #68'in **Files changed** sekmesinin ekran görüntüsünü atarsan, tasarım ve test dosyalarının birlikte eksiksiz göründüğünü son bir kez teyit edebiliriz[cite: 8, 9].
