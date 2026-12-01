# US 18–21 Ekran/Akış Taslakları ve Kontrol Senaryoları

---

## 1. US-18: Geciken Her Gün İçin Otomatik Ceza Hesabı – Ekran/Akış ve Kontrol Senaryoları

**Jira Kodu:** KKY-18 | **Sorumlu:** Enes Ulutaş | **Story Points:** 3 | **Sprint:** KKY Sprint 4

### 1.1 Ekran ve Akış Taslağı
* **Sayfa / Ekran Adı:** Ödünç İade / İade İşlemleri ve Gecikme Cezası Hesaplama Akışı
* **Görünüm / İşlem Alanları:**
  * Öğrenci ve ödünç kayıt bilgisi
  * Son iade tarihi ve iade / kontrol tarihi
  * Geciken gün sayısı (otomatik hesaplanan)
  * Günlük ceza tutarı (yürürlükteki kural tutarı)
  * Toplam ceza tutarı (`Geciken Gün × Günlük Ceza Tutarı`)
  * Ceza durumu (`"Ceza Yok"` / `"Hesaplandı"` / `"Kesinleşti - Öğrenci Hesabında"`)
* **Akış Adımları:**
  1. Sistem ödünç kaydının son iade tarihini kontrol eder.
  2. Son iade tarihinde veya öncesinde iade edilmişse gecikme günü `"0"` olur ve ceza oluşmaz.
  3. İade tarihi geçmişse gecikme gününü otomatik hesaplar ve günlük ceza tutarı ile çarpar.
  4. İade işlemi tamamlandığında ceza tutarı kesinleşir ve öğrencinin hesabında görünür (US-19 tahsilat akışına zemin oluşturur).

### 1.2 Kontrol Senaryoları
* **KS-18.1 (Zamanında / Erken İade):** Son iade tarihinde veya daha önce iade edilen kitap için gecikme günü ve ceza tutarı oluşmadığını doğrular.
* **KS-18.2 (Ceza Tutarı Formülü):** İade tarihi geçmiş kayıtlarda gecikme gününün doğru hesaplandığı ve günlük ceza tutarıyla çarpımının beklendiği gibi çalıştığı kontrol edilir.
* **KS-18.3 (İade Sonrası Kesinleşme):** Kitap iade edildiğinde cezanın kesinleştiği ve öğrencinin hesabında görüntülenebildiği doğrulanır.

---

## 2. US-19: Görevli Ceza Tahsilatı ve Makbuz Kaydı – Ekran/Akış ve Kontrol Senaryoları

**Jira Kodu:** KKY-17 | **Sorumlu:** Enes Ulutaş | **Story Points:** 3 | **Sprint:** KKY Sprint 4

### 2.1 Ekran ve Akış Taslağı
* **Sayfa / Ekran Adı:** Görevli Ceza Tahsilat ve Makbuz Kaydı Ekranı / Yeni Ödünç Uyarı Kontrol Akışı
* **Görünüm / İşlem Alanları:**
  * Öğrenci bilgisi ve açık ceza kayıtları listesi
  * Seçili ceza için `"Tahsil Et"` ve `"Tahsilatı Onayla"` aksiyonları
  * Makbuz kayıt alanları: Makbuz numarası, tarih, tutar, ödeme yöntemi, işlemi yapan görevli
  * Yeni ödünç kontrolü uyarı mesajı
* **Akış Adımları:**
  1. Görevli, öğrencinin açık ceza kayıtlarını listede görüntüler.
  2. Tahsilat başlatıldığında / onaylandığında ilgili cezanın durumu `"Ödendi"` olur; makbuz numarası, tarih, tutar ve görevli bilgisi kaydedilir.
  3. Ödenmemiş cezası bulunan bir öğrenciye yeni ödünç verilmek istendiğinde sistem görevliye uyarı mesajı gösterir.

### 2.2 Kontrol Senaryoları
* **KS-19.1 (Açık Cezaların Listelenmesi):** Görevlide öğrencinin ödenmemiş ceza
