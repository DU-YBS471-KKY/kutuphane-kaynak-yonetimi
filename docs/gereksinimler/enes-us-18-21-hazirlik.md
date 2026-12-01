# US-18–21: İş Kuralları ve Doğrulama Mantığı

## 1. US-18: Geciken Her Gün İçin Otomatik Ceza Hesabı – İş Kuralları

* **Jira Kodu:** [KKY-18](https://duybs471.atlassian.net/browse/KKY-18)
* **Sorumlu:** Enes Ulutaş
* **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor
* **Story Points:** 3 | **Sprint:** KKY Sprint 4

### Kullanıcı Hikayesi
Kütüphane görevlisi olarak, iade tarihi geçen kitaplar için gecikme cezasının otomatik hesaplanmasını istiyorum; böylece cezaları elle hesaplamak zorunda kalmayayım.

### Kabul Kriterleri
1. İade tarihi geçen her dolaylı kitap için gecikme günü otomatik hesaplanmalıdır.
2. Ceza tutarı, gecikme günü ile yönetmelikte belirtildiği gibi günlük ceza tutarının çarpımı olmalıdır.
3. İade tutarı sıfır olduğunda ceza tutarı `"0"` olarak sonuçlanmalıdır.

### İş Kuralları ve Doğrulama Mantığı
* **KS-18.1 (Gecikme Günü Hesabı):** İade tarihi geçmiş ancak henüz iade edilmemiş veya gecikmeli iade edilmiş dolaylı kitaplar için gecikme günü sistem tarafından otomatik olarak hesaplanır.
* **KS-18.2 (Ceza Tutarı Formülü):** Toplam ceza tutarı, hesaplanan gün sayısı ile yürürlükteki kuralda tanımlanan güncel günlük ceza tutarının çarpımıyla belirlenir.
* **KS-18.3 (Ceza Oluşmama Koşulu):** Son iade tarihinde veya son iade tarihinden önce iade edilen kitaplar için sistem tarafından ceza oluşturulmaz ve sonuç `"0"` olarak üretilir.
* **KS-18.4 (Hesaplama ve Görüntüleme):** Kitap iade edildiğinde hesaplanan ceza tutarı kesinleşir ve öğrencinin hesabında açık kayıt olarak işlenir.

---

## 2. US-19: Görevli Ceza Tahsilatı ve Makbuz Kaydı – İş Kuralları

* **Jira Kodu:** [KKY-17](https://duybs471.atlassian.net/browse/KKY-17)
* **Sorumlu:** Enes Ulutaş
* **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor
* **Story Points:** 3 | **Sprint:** KKY Sprint 4

### Kullanıcı Hikayesi
Kütüphane görevlisi olarak, öğrencinin hesabında kesinleşen gecikme cezalarını tahsil etmek ve makbuz oluşturmak istiyorum; böylece tahsilatlar kayıt altında olsun.

### Kabul Kriterleri
1. Öğrencinin ödenmemiş cezaları tahsilat ekranında listelenebilmelidir.
2. Tahsilat başlatıldığında ceza durumu `"Ödendi"` olmalı ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydedilmelidir.
3. Ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde sistem uyarı göstermelidir.

### İş Kuralları ve Doğrulama Mantığı
* **KS-19.1 (Tahsilat ve Makbuz Oluşturma):** Ceza tahsilatı ve makbuz oluşturma işlemi, yalnızca `"US-18 (KKY-18)"` kapsamında kesinleşmiş açık gecikme cezası kayıtları üzerinden gerçekleştirilebilir.
* **KS-19.2 (Makbuz Kaydı Kuralları):** Tahsilat onaylandığında ilgili cezanın durumu `"Ödendi"` olarak güncellenir; tahsilat tarihi, tahsil edilen tutar ve işlemi yapan görevli bilgisi zorunlu olarak kaydedilir.
* **KS-19.3 (Yeni Ödünç Uyarısı):** Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç süreci başlatılmak istendiğinde görevliye uyarı mesajı gösterilir.

---

## 3. US-20: Admin Aylık En Çok Okunanlar Raporu – İş Kuralları

* **Jira Kodu:** [KK
