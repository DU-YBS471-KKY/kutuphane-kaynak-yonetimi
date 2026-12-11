# US-05: Kitap Arama (Tasarım ve Testler)

**Sorumlu:** Esat Kor  
**Kapsam:** KKY-15 (US-05)  
**Sprint:** Sprint 1  

---

## 1. Ekran Taslağı (Wireframe)

### Kitap Arama Ekranı Taslağı (US-05 / KKY-15)
```text
+-------------------------------------------------------+
|             KÜTÜPHANE KAYNAK YÖNETİM SİSTEMİ          |
| [ Menü ] | Anasayfa | Kitap Arama | Profil | Çıkış    |
+-------------------------------------------------------+
| Kitap Arama:                                          |
| [ Yazar, Başlık veya ISBN... ]  [ Kategori Seç ▼ ]    |
|                                         [   ARA   ]   |
+-------------------------------------------------------+
| Sonuçlar:                                             |
|-------------------------------------------------------|
| ISBN          | Başlık        | Yazar     | Kategori  |
|-------------------------------------------------------|
| 978-3-16-1... | Sefiller      | V. Hugo   | Roman     |
| 978-1-23-4... | 1984          | G. Orwell | Distopya  |
+-------------------------------------------------------+
| Uyarı/Bilgi Alanı:                                    |
| (!) "Aradığınız kriterlere uygun kitap bulunamadı."   |
+-------------------------------------------------------+
```


## 2. KKY-27 Düzeltmesi: Başlıkla Arama Kuralları
 
**Hata:** "Suç ve Ceza" kitabı kataloğda kayıtlı olmasına rağmen başlığıyla aranınca "Aradığınız kriterlere uygun kitap bulunamadı." uyarısı çıkıyor.
**Neden:** US-05 kabul kriteri 1 başlıkla aramayı kapsıyor, ancak mevcut kontrol senaryolarında (KS-05-01) başlıkla arama yer almıyor ve arama kuralları (kısmi eşleşme, büyük/küçük harf, Türkçe karakter) tanımlanmamış.
 
### Arama Kuralları
 
| Kural | Davranış |
| :--- | :--- |
| KR-27.1 Kapsam | Tek arama kutusu yazar adı, kitap başlığı ve ISBN'i kapsar. |
| KR-27.2 Kısmi eşleşme | Başlığın bir parçası yazıldığında (ör. "Suç") başlığı bu metni içeren kitaplar listelenir. |
| KR-27.3 Büyük/küçük harf | "suç ve ceza" ile "Suç ve Ceza" aynı sonucu verir. |
| KR-27.4 Türkçe karakter | "suc ve ceza" yazıldığında "Suç ve Ceza" listelenir (ç, ğ, ı, ö, ş, ü karakterleri ASCII karşılıklarıyla eşleşir). |
| KR-27.5 Boşluk | Baştaki ve sondaki boşluklar yok sayılır; kelimeler arasındaki birden fazla boşluk tek boşluk gibi işlenir. |
| KR-27.6 Sonuç yoksa | Eşleşme yoksa mevcut uyarı gösterilir: "Aradığınız kriterlere uygun kitap bulunamadı." |
| KR-27.7 ISBN | ISBN araması tam eşleşme olarak kalır (değişiklik yok). |
 
### Ekran Taslağı (Düzeltme Sonrası)
 
```text
+-------------------------------------------------------+
| Kitap Arama:                                          |
| [ Yazar, Başlık veya ISBN... ]  [ Kategori Seç ▼ ]    |
|                                         [   ARA   ]   |
+-------------------------------------------------------+
| Girdi: "suc ve ceza"                                  |
| Sonuç: 1 kitap                                        |
|-------------------------------------------------------|
| ISBN          | Başlık        | Yazar     | Kategori  |
|-------------------------------------------------------|
| 978-...       | Suç ve Ceza   | F. Dostoyevski | Roman |
+-------------------------------------------------------+
```
 
Not: Yukarıdaki ekran taslağı, mevcut arama alanının yalnızca başlık sonucunun doğru gösterilmesini örnekler. Yeni bir alan veya bileşen eklenmez.
 
