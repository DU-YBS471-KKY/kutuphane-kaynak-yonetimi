# US 18–21 Ekran/Akış Taslakları ve Kontrol Senaryoları

---

## 1. US-18: Geciken Her Gün İçin Otomatik Ceza Hesabı – Ekran/Akış ve Kontrol Senaryoları

**Jira Kodu:** KKY-18 | **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor | **Sorumlu:** Enes Ulutaş | **Story Points:** 5 | **Sprint:** KKY Sprint 4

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

**Jira Kodu:** KKY-17 | **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor | **Sorumlu:** Enes Ulutaş | **Story Points:** 3 | **Sprint:** KKY Sprint 4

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
* **KS-19.1 (Açık Cezaların Listelenmesi):** Görevlide öğrencinin ödenmemiş ceza kayıtlarının eksiksiz görülebildiği kontrol edilir.
* **KS-19.2 (Tahsilat ve Makbuz Kaydı):** Tahsilat yapıldığında durumun `"Ödendi"` ye geçtiği ve makbuz numarası, tarih, tutar ile görevli bilgisinin kaydedildiği doğrulanır.
* **KS-19.3 (Yeni Ödünç Uyarısı):** Ödenmemiş cezası olan öğrenci için yeni ödünç işleminde sistemin uyarı verdiği kontrol edilir.

---

## 3. US-20: Admin Aylık En Çok Okunanlar Raporu – Ekran/Akış ve Kontrol Senaryoları

**Jira Kodu:** KKY-16 | **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor | **Sorumlu:** Enes Ulutaş | **Story Points:** 5 | **Sprint:** KKY Sprint 4

### 3.1 Ekran ve Akış Taslağı
* **Sayfa / Ekran Adı:** `"Admin"` Yöneticisi (Görevli) Aylık En Çok Okunanlar Rapor Ekranı
* **Görünüm / İşlem Alanları:**
  * Ay ve yıl seçim filtreleri
  * Rapor listesi / tablosu: Kitap adı, yazar, ödünç sayısı (ödünç sayısına göre sıralı)
  * Boş kayıt durumu mesajı: `"Bu ay için kayıt bulunamadı"`
  * Yetki kontrolü: Yalnızca yönetici rolüne açık erişim
* **Akış Adımları:**
  1. Yönetici rapora girer, ay ve yıl seçer ve raporu getirir.
  2. Seçilen dönemde ödünç kaydı varsa kitaplar ödünç sayısına göre sıralı olarak (Kitap adı, yazar, ödünç sayısı) listelenir.
  3. Seçilen ayda ödünç kaydı yoksa `"Bu ay için kayıt bulunamadı"` mesajı gösterilir.
  4. Yönetici rolü dışındaki kullanıcıların rapora erişimi engellenir.

### 3.2 Kontrol Senaryoları
* **KS-20.1 (Ay/Yıl Filtresi ve Sıralama):** Seçilen ay ve yıla göre kitapların ödünç sayısına göre sıralı (Kitap adı, yazar, ödünç sayısı) listelendiği kontrol edilir.
* **KS-20.2 (Boş Kayıt Durumu):** Seçilen ayda ödünç kaydı bulunmadığında `"Bu ay için kayıt bulunamadı"` mesajının görüntülendiği doğrulanır.
* **KS-20.3 (Yetki Kontrolü):** Yönetici rolü dışındaki kullanıcıların raporu görüntüleyemediği kontrol edilir.

---

## 4. US-21: Kitap Detayından Güvenli Sosyal Medya Paylaşımı – Ekran/Akış ve Kontrol Senaryoları

**Jira Kodu:** KKY-26 | **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor | **Sorumlu:** Enes Ulutaş | **Story Points:** 2 | **Sprint:** KKY Sprint 4

### 4.1 Ekran ve Akış Taslağı
* **Sayfa / Ekran Adı:** Kitap Detay Ekranı – Sınırlı Paylaşım Onay Akışı
* **Görünüm / İşlem Alanları:**
  * `"Paylaş"` aksiyonu
  * Paylaşım onay adımı / penceresi
  * Kapsam içi veriler: Yalnızca **Kitap Adı** ve **Yazar** bilgisi
  * Kapsam dışı / aktarılmayanlar: Sosyal medya hesabı bağlama ekranı yok; öğrenci bilgisi veya ödünç geçmişi aktarılmaz
* **Akış Adımları:**
  1. Kullanıcı kitap detay ekranında `"Paylaş"` aksiyonunu tetikler.
  2. Sistem paylaşım öncesinde kullanıcıdan açık onay alır.
  3. Onay verildiğinde yalnızca **Kitap Adı** ve **Yazar** bilgisi paylaşılır; sosyal medya hesabı bağlama yapılmaz ve kişisel veri / ödünç geçmişi aktarılmaz.

### 4.2 Kontrol Senaryoları
* **KS-21.1 (Açık Onay ve Sınırlı Veri):** Paylaşım öncesi açık onay alındığı ve yalnızca kitap adı ile yazar bilgisinin aktarıldığı kontrol edilir.
* **KS-21.2 (Kapsam Dışı Alanlar):** Öğrenci bilgisi veya ödünç geçmişinin paylaşılmadığı ve harici sosyal medya hesabı bağlama ekranının bulunmadığı doğrulanır.
