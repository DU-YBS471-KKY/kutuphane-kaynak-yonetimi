# US-18–21: İş Kuralları ve Doğrulama Mantığı

## 1. US-18: Geciken Her Gün İçin Otomatik Ceza Hesabı – İş Kuralları

- **Jira Kodu:** [KKY-18](https://duybs471.atlassian.net/browse/KKY-18)
- **Sorumlu:** Enes Ulutaş
- **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor
- **Story Points:** 5 | **Sprint:** KKY Sprint 4

### Kullanıcı Hikayesi
Kütüphane görevlisi olarak, iade tarihi geçen kitaplar için gecikme cezasının otomatik hesaplanmasını istiyorum; böylece cezaları elle hesaplamak zorunda kalmayayım.

### Kabul Kriterleri
1. İade tarihi geçen her dolaylı kitap için gecikme günü otomatik hesaplanmalıdır.
2. Ceza tutarı, gecikme günü ile yürürlükteki kuralda tanımlanan günlük ceza tutarının çarpımı olmalıdır.
3. Gecikme günü sıfır veya iade tutarı sıfır olduğunda ceza tutarı `"0"` olarak sonuçlanmalıdır.

### İş Kuralları ve Doğrulama Mantığı
- **KS-18.1 (Gecikme Günü Hesabı):** İade tarihi geçmiş ancak henüz iade edilmemiş veya gecikmeli iade edilmiş dolaylı kitaplar için gecikme günü sistem tarafından otomatik olarak hesaplanır.
- **KS-18.2 (Ceza Tutarı Formülü):** Toplam ceza tutarı, hesaplanan gün sayısı ile yürürlükteki kuralda tanımlanan güncel günlük ceza tutarının çarpımıyla belirlenir.
- **KS-18.3 (Ceza Oluşmama Koşulu):** Son iade tarihinde veya son iade tarihinden önce iade edilen kitaplar için sistem tarafından ceza oluşturulmaz ve sonuç `"0"` olarak üretilir.
- **KS-18.4 (Hesaplama ve Görüntüleme):** Kitap iade edildiğinde hesaplanan ceza tutarı kesinleşir ve öğrencinin hesabında açık kayıt olarak işlenir.

---

## 2. US-19: Görevli Ceza Tahsilatı ve Makbuz Kaydı – İş Kuralları

- **Jira Kodu:** [KKY-17](https://duybs471.atlassian.net/browse/KKY-17)
- **Sorumlu:** Enes Ulutaş
- **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor
- **Story Points:** 3 | **Sprint:** KKY Sprint 4

### Kullanıcı Hikayesi
Kütüphane görevlisi olarak, öğrencinin hesabında kesinleşen gecikme cezalarını tahsil etmek ve makbuz oluşturmak istiyorum; böylece tahsilatlar kayıt altında olsun.

### Kabul Kriterleri
1. Öğrencinin ödenmemiş cezaları tahsilat ekranında listelenebilmelidir.
2. Tahsilat başlatıldığında ceza durumu `"Ödendi"` olmalı ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydedilmelidir.
3. Ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde sistem uyarı göstermelidir.

### İş Kuralları ve Doğrulama Mantığı
- **KS-19.1 (Tahsilat ve Makbuz Oluşturma):** Ceza tahsilatı ve makbuz oluşturma işlemi, yalnızca `"US-18 (KKY-18)"` kapsamında kesinleşmiş açık gecikme cezası kayıtları üzerinden gerçekleştirilebilir.
- **KS-19.2 (Makbuz Kaydı Kuralları):** Tahsilat onaylandığında ilgili cezanın durumu `"Ödendi"` olarak güncellenir; tahsilat tarihi, tahsil edilen tutar ve işlemi yapan görevli bilgisi zorunlu olarak kaydedilir.
- **KS-19.3 (Yeni Ödünç Uyarısı):** Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç süreci başlatılmak istendiğinde görevliye uyarı mesajı gösterilir.

---

## 3. US-20: Admin Aylık En Çok Okunanlar Raporu – İş Kuralları

- **Jira Kodu:** [KKY-16](https://duybs471.atlassian.net/browse/KKY-16)
- **Sorumlu:** Enes Ulutaş
- **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor
- **Story Points:** 5 | **Sprint:** KKY Sprint 4

### Kullanıcı Hikayesi
Sistem yöneticisi (Admin) olarak, aylık en çok ödünç alınan kitapların raporunu görmek istiyorum; böylece koleksiyon ve satın alma kararlarımı veriye dayandırabileyim.

### Kabul Kriterleri
1. Yönetici ay ve yıl seçerek raporu görüntüleyebilmelidir.
2. Seçilen ay ve yıla göre en çok ödünç alınan kitaplar ödünç sayısına göre sıralı listelenmelidir (Kitap Adı, Yazar, Ödünç Sayısı).
3. Seçilen ayda ödünç hiç yoksa `"Bu ay için kayıt bulunamadı"` mesajı gösterilmelidir.
4. Raporu yalnızca yönetici rolü görüntüleyebilmelidir.

### İş Kuralları ve Doğrulama Mantığı
- **KS-20.1 (Ay/Yıl Filtresi ve Erişim):** Aylık en çok okunanlar raporu ekranına yalnızca `"Admin"` rolüne sahip kullanıcılar erişebilir; `"Öğrenci"` ve `"Kütüphane Görevlisi"` rollerinde erişim engellenir.
- **KS-20.2 (Listeleme ve Sıralama):** Seçilen ay ve yıla ait kayıtlar gruplanarak ödünç sayısına göre azalan sırada listelenir; her satırda kitap adı, yazar ve toplam ödünç sayısı gösterilir.
- **KS-20.3 (Boş Kayıt Durumu):** Seçilen ay ve yıl aralığında herhangi bir ödünç işlemi bulunmuyorsa tablo yerine standart olarak `"Bu ay için kayıt bulunamadı"` mesajı gösterilir.

---

## 4. US-21: Kitap Detayından Güvenli Paylaşım – İş Kuralları

- **Jira Kodu:** [KKY-26](https://duybs471.atlassian.net/browse/KKY-26)
- **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor
- **Sorumlu:** Enes Ulutaş
- **Story Points:** 2 | **Sprint:** KKY Sprint 4

### Kullanıcı Hikayesi
Öğrenci (Üye) olarak, kitap detay ekranında yaptığım temel bilgileri içeren sınırlı kapsamda paylaşım yapmak istiyorum; böylece kişisel verilerim korunurken kitap bilgileri paylaşılabilsin.

### Kabul Kriterleri
1. Paylaşım kapsamı yalnızca seçilen açık kitap adı ve yazar bilgisini paylaşım kapsamına dahil etmelidir.
2. Paylaşım işlemi kullanıcının açık onayı olmadan gerçekleşmemelidir.
3. Sosyal medya hesabı bağlama, kişisel ortam açma ve kişisel veri aktarımı yapılmamalıdır.

### İş Kuralları ve Doğrulama Mantığı
- **KS-21.1 (Sınırlı Veri Kapsamı):** Paylaşım aksiyonu yalnızca açık `"Kitap Adı"` ve `"Yazar"` bilgileriyle sınırlandırılır; sosyal medya hesabı bağlama ve kişisel ortam açma özellikleri kapsam dışıdır.
- **KS-21.2 (Kişisel Veri Koruması):** Öğrenci ad-soyad, öğrenci numarası ve ödünç geçmişi gibi kişisel bilgiler kişisel veri olarak aktarılmaz.
- **KS-21.3 (Kullanıcı Onayı ve Güvenli Akış):** Paylaşım bağlantısı veya modal penceresi yalnızca kullanıcının açık onayıyla oluşturulur ve harici herhangi bir paylaşım tetiklenmez.
