# US 19 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 09 Aralık 2026
Jira: KKY-17 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek tahsilat veya harici hesap bağlantısı yoktur. Sonuç sütununa Esat Kor’un 11 Aralık 2026 tarihli bağımsız belge/akış kontrolü aktarılmıştır.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 09.12.2026. 20000001 ("Örnek Öğrenci"): Örnek Kitap A ile açık ceza kaydı bulunup görevli tahsilatı tamamlayıp makbuz kaydı oluşturuyor. 20000002 ("Örnek Öğrenci 2"): Ödenmemiş ceza durumuyla yeni ödünç isteme durumu kontrol edilir.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-19.1 | 1 | 20000001 ("Örnek Öğrenci") için tahsilat ekranı açılır ve açık/kesinleşmiş ceza kayıtları kontrol edilir. | Öğrencide bulunduğu cezalar tahsilat ekranında listelenebilir; tahsilat ve makbuz yalnızca US-18 (KKY-16) kapsamında kesinleşip açık görünen cezalar üzerinden yapılabilir. | Tasarım ve tahsilat akışı (`M 01`) | Esat, 11 Aralık: Uyumlu. M 01’de açık ceza listeleniyor; tahsilat yalnız US-18 kapsamında kesinleşmiş açık kayıt üzerinden başlatılıyor. |
| US-19.2 | 2 | Tahsilat tamamlanır ve makbuz kaydı oluşturulur. | Tahsilat tamamlandığında ilgili cezanın durumu "Ödendi" olur ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydı zorunlu olarak oluşturulur. | Tasarım ve tahsilat akışı (`M 02`) | Esat, 11 Aralık: Uyumlu. M 02’de tahsilat sonrası durum Ödendi oluyor; makbuz no, tarih, tutar ve görevli alanları zorunlu kaydediliyor. |
| US-19.3 | 3 | Ödenmemiş cezası bulunan 20000002 ("Örnek Öğrenci 2") için yeni ödünç verilmek istendiğinde sistem davranışı kontrol edilir. | Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç alınmak istendiğinde görevliye uyarı mesajı gösterilir. | Tasarım ve ceza kuralı (`M 03`) | Esat, 11 Aralık: Uyumlu. M 03’te ödenmemiş cezası olan öğrencinin yeni ödünç denemesinde görevliye uyarı gösteriliyor. |

## Bağımsız kontrol ve aktarım kaydı

Bağımsız kontrol: Esat Kor, 11 Aralık 2026. 3/3 senaryo belge ve akış açısından uyumlu. Çalışan uygulamada test yapılmadı.

Mert Seçkin, 11 Aralık 2026: Esat’ın Jira KKY-17 ve PR #63 üzerinde yayımladığı gözlemleri sonuç sütununa aktardım. Kontrolü yapan Esat’tır; bu aktarım yeni bir test veya Esat adına verilmiş yeni bir onay değildir.

Kaynaklar: [Esat’ın Jira kontrol kaydı](https://dagdelen41.atlassian.net/browse/KKY-17), [PR #63 kontrol yorumu](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/63#issuecomment-7621461695).

