# US 18-21: İş Kuralları ve Doğrulama Mantığı

- **Kapsam:** Sprint 4 | 18 SP / Planlanan 0 SP / Kalan 0 SP
- **Öncelik Sırası:** US-18 -> US-19 -> US-20 -> US-21 (0.Aralık'ta US-18/US-19 belgeleri kapsamınca US-20 Product Backlog'a alınır)

---

## 1. US 18: Geciken Her Gün İçin Otomatik Ceza Hesabı - İş Kuralları

- **Jira Konu:** [KKY-16](https://dagdelen41.atlassian.net/browse/KKY-16)
- **Sorumlu:** Enes Ulutaş
- **Story Points:** 5 | **Jira Story Points:** 5

### Kullanıcı Hikayesi
Kütüphane görevlisi olarak, iade tarihi geçen kitaplar için gecikme cezasını otomatik hesaplatmak istiyorum; böylece cezaları elle hesaplamak zorunda kalmayayım.

### Kabul Kriterleri
1. İade tarihi geçen her dolaylı veya doğrudan iade edilen kitap için gecikme günü otomatik hesaplanır.
2. Ceza tutarı, gecikme günü ile günlük ceza tutarının çarpımıdır.
3. Kitap iade edildiğinde ceza tutarı kesinleşir ve öğrencinin hesabında görünür.
4. İade tarihinden önce veya o gün iade edilen kitap için ceza oluşmaz.

### İş Kuralları ve Doğrulama Mantığı
- **US-18.1 (Gecikme Günü Hesabı):** İade tarihi geçmiş ancak henüz iade edilmemiş veya görüldü/iade edilmiş kitaplar için gecikme günü sistem tarafından otomatik olarak hesaplanır.
- **US-18.2 (Ceza Tutarı Hesabı):** Toplam ceza tutarı, hesaplanan gecikme günü sayısı ile yürürlükteki kurala tanımlı günlük ceza tutarının çarpımıyla belirlenir.
- **US-18.3 (İade Durumu ve Ceza Kesinleşmesi):** Kitap iade edildiğinde ceza tutarı kesinleşir ve öğrencinin hesabında açık kayıt olarak işlenir.
- **US-18.4 (Zamanında İade Kuralı):** İade tarihinden önce veya o gün iade edilen kitaplar için ceza oluşturulmaz ve sonuç "0" olarak üretilir.

---

## 2. US 19: Görevli Ceza Tahsilatı ve Makbuz Kaydı - İş Kuralları

- **Jira Konu:** [KKY-17](https://dagdelen41.atlassian.net/browse/KKY-17)
- **Sorumlu:** Enes Ulutaş
- **Story Points:** 3 | **Jira Story Points:** 3

### Kullanıcı Hikayesi
Kütüphane görevlisi olarak, öğrencide bulunan kesinleşmiş gecikme cezalarını tahsil etmek ve makbuz oluşturmak istiyorum böylece tahsilatlar kayıt altında olsun.

### Kabul Kriterleri
1. Öğrencinin bulunduğu cezalar tahsilat ekranında listelenebilmelidir.
2. Tahsilat tamamlandığında ceza durumu "Ödendi" olur ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydedilebilmelidir.
3. Ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde sistem uyarı göstermelidir.

### İş Kuralları ve Doğrulama Mantığı
- **US-19.1 (Tahsilat ve Makbuz Oluşturma):** Ceza tahsilatı ve makbuz oluşturma işlemi, yalnızca "US-18 (KKY-16)" kapsamında kesinleşip açık görünen ceza kayıtları üzerinden gerçekleştirilebilir.
- **US-19.2 (Tahsilat Durumu ve Makbuz Kayıtları):** Tahsilat onaylandığında ilgili cezanın durumu "Ödendi" olarak güncellenir; makbuz numarası, tarih, tutar ve işlemi yapan görevli bilgisi zorunlu olarak kaydedilir.
- **US-19.3 (Yeni Ödünç Uyarısı):** Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç alınmak istendiğinde görevliye uyarı mesajı gösterilir.

---

## 3. US 20: Admin Aylık En Çok Okunanlar Raporu - İş Kuralları

- **Jira Konu:** [KKY-18](https://dagdelen41.atlassian.net/browse/KKY-18)
- **Sorumlu:** Enes Ulutaş
- **Story Points:** 5 | **Jira Story Points:** 5

### Kullanıcı Hikayesi
Sistem yöneticisi (Admin) olarak, aylık en çok ödünç alınan kitapların raporunu görmek istiyorum böylece kütüphane koleksiyonunu ve satın alma kararlarımı veriye dayandırabileyim.

### Kabul Kriterleri
1. Yönetici ay ve yıl seçerek raporu görüntüleyebilmelidir.
2. Seçilen ay ve yıla göre en çok ödünç alınan kitaplar ödünç sayısına göre sıralı listelenmelidir (Kitap Adı, Yazar, Ödünç Sayısı).
3. Rapor yoksa yönetici makul bilgi görebilmelidir ("Bu ay için kayıt bulunamadı").

### İş Kuralları ve Doğrulama Mantığı
- **US-20.1 (Ay/Yıl Filtresi ve Erişim):** Aylık en çok okunanlar raporu ekranına yalnızca "Admin" rolüne sahip kullanıcılar erişebilir; "Öğrenci" ve "Kütüphane Görevlisi" rollerinde erişim engellenir.
- **US-20.2 (Ödünç Sayısına Göre Sıralama):** Seçilen ay ve yıla göre en çok ödünç alınan kitaplar ödünç sayısına göre azalan sırada listelenir; her satırda kitap adı, yazar ve toplam ödünç sayısı gösterilir.
- **US-20.3 (Boş Kayıt Durumu):** Seçilen ay ve yıl aralığında herhangi bir ödünç işlemi bulunmazsa tablo yerine standart olarak "Bu ay için kayıt bulunamadı" mesajı gösterilir.

---

## 4. US 21: Kitap Detayından Güvenli Paylaşım - İş Kuralları

- **Jira Konu:** [KKY-26](https://dagdelen41.atlassian.net/browse/KKY-26)
- **Sorumlu:** Enes Ulutaş
- **Story Points:** 2 | **Jira Story Points:** 2

### Kullanıcı Hikayesi
Öğrenci (Üye) olarak, kitap detay ekranında yaptığım temel bilgileri içeren sınırlı kapsamda paylaşım yapmak istiyorum böylece kişisel verilerimi korurken kitap bilgilerini paylaşabileyim.

### Kabul Kriterleri
1. Paylaşım içeriğinde yalnızca seçilen açık kitap adı ve yazar bilgisi paylaşım kapsamına dahil olmalıdır.
2. Paylaşım işlemi kullanıcının açık onayı olmadan gerçekleşmemelidir.
3. Harici sosyal medya hesabı bağlama, kişisel ortam açma ve kişisel veri aktarımı yapılmamalıdır.

### İş Kuralları ve Doğrulama Mantığı
- **US-21.1 (Yalnızca Açık Kitap ve Yazar Bilgisi):** Paylaşım aksiyonu yalnızca açık "Kitap Adı" ve "Yazar" bilgisiyle sınırlandırılır; sosyal medya hesabı bağlama ve kişisel ortam açma özellikleri kapsam dışıdır.
- **US-21.2 (Kişisel Veri Korunması):** Öğrenci ad-soyadı, öğrenci numarası ve ödünç geçmişi gibi kişisel bilgiler kişisel veri olarak aktarılmaz.
- **US-21.3 (Kullanıcı Onayı ve Güvenli Akış):** Paylaşım bağlantısı veya modal penceresi yalnızca kullanıcının açık onayıyla oluşturulur ve harici herhangi bir paylaşım tetiklenmez.
