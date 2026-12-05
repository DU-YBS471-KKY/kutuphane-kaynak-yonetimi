# US 20 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 05 Aralık 2026
Jira: KKY-18 | Sprint 4

Senaryoları kabul kriterleri ve rapor ekranı/tasarım kayıtları üzerinden hazırladım. Bu bir belge kontrolüdür; gerçek rapor sorgusu veya canlı veri çekimi yapılmaz. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 05.12.2026. Yönetici rolüyle aylık en çok okunanlar raporu kontrol edilir; Kasım 2026 seçildiğinde "Örnek Kitap A" (Yazar: "Örnek Yazar A", 12 ödünç) ve "Örnek Kitap B" (Yazar: "Örnek Yazar B", 8 ödünç) listelenir; Aralık 2026 seçildiğinde ilgili ayda ödünç kaydı olmadığı varsayılır.

| Kod | Kriter | Kontrol girdisi ve adım | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| KS-20-01 | 1 | Yönetici hesabı ile rapor ekranı açılır; ay olarak Kasım ve yıl olarak 2026 seçilip rapor oluşturulur. | Yalnızca Yönetici rolü erişir; kitaplar ödünç sayısına göre çoktan aza sıralanır ve kitap adı, yazar adı ile ödünç sayısı görünür. | Tasarım ve rapor akışı | Devam Ediyor |
| KS-20-02 | 2 | Yönetici rolü ile ödünç kaydı bulunmayan Aralık 2026 dönemi seçilip rapor görüntülenir. | "Bu ay için kayıt bulunamadı" mesajı gösterilir. | Tasarım ve rapor akışı | Devam Ediyor |

Kontrol için `tasarim/` ve `docs/` altındaki US-20 rapor ekranı kayıtlarına bakılmalı.
