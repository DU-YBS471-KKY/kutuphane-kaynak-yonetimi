# US-20: Admin Aylık En Çok Okunanlar Raporu – Ekran ve Akış Taslağı

- **Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 05 Aralık 2026
- **Jira:** `KKY-16` | **Üst Öğe / Epic:** `KKY-14 Ceza ve Rapor` | **Sprint:** `KKY Sprint 4` | **Story Points:** `5 SP`
- **Durum:** Sprint 4 kapsamında hazırlandı; inceleme ve ürün onayı bekliyor.

Sistem yöneticisinin (Admin) seçilen ay ve yıla göre en çok ödünç alınan kitapları görebilmesini bu ekranla kurgular. Rapor ekranının yalnızca Admin rolüne açık eriştiği tablolar taslak niteliğindedir.

## AA-20.1 Ay/Yıl Filtresi ve En Çok Okunanlar Listesi

RAPORLAMA PANELİ (AYLIK EN ÇOK OKUNANLAR)  Rol: Admin
Seçili Dönem: Kasım 2026                   [ Raporu Getir ]
Rapor Listesi (Ödünç Sayısına Göre Azalan Sıralı):
1 | Kitap Adı A | Yazar A | Ödünç Sayısı: 20
2 | Kitap Adı B | Yazar B | Ödünç Sayısı: 12
3 | Kitap Adı C | Yazar C | Ödünç Sayısı: 7

Bütün sayılar ay ve yıla ait kayıtları ödünç sayısına göre azalan sıralı olarak (Kitap Adı, Yazar, Ödünç Sayısı) gösterir.

## AA-20.2 Boş Kayıt ve Yetki Kontrolü Durumu

RAPOR ERİŞİM KONTROLÜ             Rol: Admin
Seçili Dönem: Aralık 2026
Boş Kayıt Mesajı: "Bu ay için kayıt bulunamadı"
Yetki Durumu: Yalnızca Admin rolüne açık; yetkisiz rollerde erişim engellenir.

Seçilen ayda ödünç işlemi yoksa `"Bu ay için kayıt bulunamadı"` mesajı gösterilir; Admin dışındaki roller raporu görüntüleyemez.

## AA-20.3 İşlem Sırası

Rapor ekranı açıldığında -> Kullanıcının rolünü (`"Admin"`) doğrula
  -> Yetkisizse erişimi engelle -> Ay ve yıl seçimi al
  -> Seçili ay ve yıla göre kayıtları ödünç sayısına göre sıralı listele
  -> Kayıt yoksa `"Bu ay için kayıt bulunamadı"` mesajı göster

| Kabul Kriteri veya Kapsam Kuralı | Davranış Kanıtı | Kontrol Kaydı |
| :--- | :--- | :--- |
| 1. Seçilen ay ve yıla göre kitaplar ödünç sayısına göre sıralı listelenir | AA-20.1 ve İşlem sırası | `KS-20.1` / `KS-20.2` |
| 2. Kayıt yoksa `"Bu ay için kayıt bulunamadı"` mesajı gösterilir | AA-20.2 ve İşlem sırası | `KS-20.2` / `KS-20.3` |
| 3. Raporu yalnızca Admin rolü görüntüleyebilir | AA-20.2 ve İşlem sırası | `KS-20.2` / `KS-20.3` |

## AA-20.4 PO Kuralları

Sprint 4 kapsam ve gereksinim dokümanlarına göre aşağıdaki kurallar esas alınır:

- Rapor ekranında yalnızca Admin'in erişebileceği görseller gösterilir ve kapsam dışı alan eklenmez.
- Sistem kapsam ve güvenlik kuralları PO tarafından teyit edilir.

[Kontrol senaryoları](./us-18-21-ekran-ve-senaryolar.md) | [Gereksinimler](./enas-us-18-21-hazirlik.md)
