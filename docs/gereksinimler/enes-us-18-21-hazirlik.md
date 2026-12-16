## 1. US-18: Gecikmeli Her Gün İçin Otomatik Ceza Hesabı - İş Kuralları

* **Jira Konu:** [KKY-16](https://dagdelen41.atlassian.net/browse/KKY-16)
* **Öncelik:** Orta
* **Story Puanı:** 5 | **Jira Story Puanı:** 5

### Kullanıcı Hikayesi
Kütüphane görevlisi olarak, iade tarihi geçen kitaplar için gecikme sonucunu otomatik hesaplamak istiyorum; böylece cezaları elle hesaplamak zorunda kalmayayım.

### Kabul Kriterleri
1. İade tarihi geçen her ödünç kaydı için gecikme günü otomatik hesaplanır.
2. Ceza tutarı, gecikme günü ile yürürlükteki günlük ceza tutarının çarpımıdır.
3. İade tarihi veya ceza durumu kitap detayıyla ve öğrencinin hesabında görünür.
4. İade tarihinden önce veya o gün iade edilen kitap için ceza oluşmaz.

### İş Kuralları ve Doğrulama Mantığı
* **US-18.1 (Gecikme Günü Hesabı):** İade tarihi geçen her ödünç kaydı için gecikme günü sistem tarafından otomatik hesaplanır.
* **US-18.2 (Ceza Tutarı Hesabı):** Ceza tutarı, hesaplanan gecikme günü ile yürürlükteki kuralda tanımlı günlük ceza tutarının çarpımıyla belirlenir.
* **US-18.3 (İade Tarihi ve Ceza Görünürlüğü):** Kitap iade edildiğinde ceza tutarı kesinleşir ve öğrencinin hesabında görünür.
* **US-18.4 (Zamanında İade Kuralı):** İade tarihinden önce veya o gün iade edilen kitap için ceza oluşmaz.

## 2. US-19: Görevli Ceza Tahsilatı ve Makbuz Kaydı - İş Kuralları

* **Jira Konu:** [KKY-17](https://dagdelen41.atlassian.net/browse/KKY-17)
* **Öncelik:** Orta
* **Story Puanı:** 3 | **Jira Story Puanı:** 3

### Kullanıcı Hikayesi
Kütüphane görevlisi olarak, öğrencide bulunan borçları/gecikme cezalarını tahsil etmek ve makbuz oluşturmak istiyorum; böylece tahsilat bilgileri kayıt altında olsun.

### Kabul Kriterleri
1. Öğrencide bulunduğu cezalar tahsilat ekranında listelenebilmelidir.
2. Tahsilat tamamlandığında ceza durumu "Ödendi" olur ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydedilebilmelidir.
3. Ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde sistem uyarı göstermelidir.

### İş Kuralları ve Doğrulama Mantığı
* **US-19.1 (Ceza Tahsilatı ve Makbuz Oluşturma):** Ceza tahsilatı ve makbuz oluşturma işlemi, yalnızca "US-18 (KKY-16)" kapsamında kesinleşmiş açık gecikme ceza kayıtları üzerinden gerçekleştirilebilmelidir.
* **US-19.2 (Tahsilat Durumu ve Makbuz Kaydı):** Tahsilat onaylandığında ilgili cezanın durumu "Ödendi" olarak güncellenir; tarih, tutar ve işlemi yapan görevli bilgileri zorunlu olarak kaydedilir.
* **US-19.3 (Yeni Ödünç Uyarısı):** Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç alınmak istendiğinde görevliye uyarı mesajı gösterilir.

## 3. US-20: Admin Aylık En Çok Okunanlar Raporu - İş Kuralları

* **Jira Konu:** [KKY-18](https://dagdelen41.atlassian.net/browse/KKY-18)
* **Öncelik:** Düşük
* **Story Puanı:** 5 | **Jira Story Puanı:** 5

### Kullanıcı Hikayesi
Sistem yöneticisi (Admin) olarak, aylık en çok ödünç alınan kitapların raporunu görmek istiyorum; böylece kütüphane koleksiyonunu ve satın alma kararlarımı veriye dayandırabileyim.

### Kabul Kriterleri
1. Yönetici aylık ay ve yıl seçerek raporu görüntüleyebilmelidir.
2. Seçilen ay ve yıla göre en çok ödünç alınan kitaplar ödünç sayısına göre sıralı listelenmelidir (Kitap Adı, Yazar, Ödünç Sayısı).
3. Rapor yoksa yönetici makul bilgi görmelidir ("Bu ay için kayıt bulunamadı").

### İş Kuralları ve Doğrulama Mantığı
* **US-20.1 (Rol Bazlı Erişim ve Ay/Yıl Filtresi):** Aylık en çok okunanlar raporu ekranını yalnızca "Admin" rolüne sahip kullanıcılar erişebilir; "Öğrenci" ve "Kütüphane Görevlisi" rollerinde erişim engellenir.
* **US-20.2 (Ödünç Sayısına Göre Sıralama):** Seçilen ay ve yıla göre en çok ödünç alınan kitaplar ödünç sayısına göre azalan sırada listelenir; her satırda kitap adı, yazar ve toplam ödünç sayısı gösterilir.
* **US-20.3 (Boş Kayıt Durumu):** Seçilen ay ve yıl aralığında herhangi bir ödünç işlemi bulunmazsa tablo yerine standart olarak "Bu ay için kayıt bulunamadı" mesajı gösterilir.

## 4. US-21: Kitap Detayından Güvenli Paylaşım - İş Kuralları

* **Jira Konu:** [KKY-26](https://dagdelen41.atlassian.net/browse/KKY-26)
* **Öncelik:** Düşük
* **Story Puanı:** 2 | **Jira Story Puanı:** 2

### Kullanıcı Hikayesi
Öğrenci (Üye) olarak, kitap detay ekranında yaptığım işlemin kapsamı hakkında paylaşım yapmak istiyorum; böylece bilgileri kontrollü tutarken kitap bilgilerini paylaşabileyim.

### Kabul Kriterleri
1. Paylaşım işlemi kullanıcının açık onayı olmadan gerçekleşmez.
2. Paylaşım içeriğinde yalnızca seçilen açık kitap adı ve yazar bilgisi paylaşım kapsamına dahil olmalıdır; kişisel veri aktarımı yapılmamalıdır.
3. Harici sosyal medya hesabı bağlama veya kişisel ortam açma işlemi yapılmamalıdır.

### İş Kuralları ve Doğrulama Mantığı
* **US-21.1 (Açık Onay):** Kullanıcı onayı olmadan paylaşım bağlantısı/penceresi oluşturulmaz ve herhangi bir paylaşım tetiklenmez.
* **US-21.2 (Sınırlı İçerik ve Kişisel Veri Koruması):** Paylaşım yalnızca seçilen açık kitap adı ve yazar bilgisini kapsar; ad-soyad, numara, ödünç geçmişi veya kişisel ortam açma işlemi yapılmaz.
* **US-21.3 (Harici Hesap Bağlanmaması):** Uygulamada harici sosyal medya hesabı bağlama özelliği veya akışı bulunmaz.
