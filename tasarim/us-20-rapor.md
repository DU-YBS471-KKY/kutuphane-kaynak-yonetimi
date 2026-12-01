# US 20: Admin Aylık En Çok Okunanlar Raporu – Ekran ve Akış Taslağı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 01 Aralık 2026
**Jira:** KKY-16 | **Üst Öğe / Epic:** KKY-14 Ceza ve Rapor | **Sprint 4** | **5 SP**
**Durum:** Sprint 4 kapsamında hazırlandı; kapsam ve ürün onayı takibindedir.

Sistem yöneticisinin (Admin) seçilen ay ve yıla göre en çok ödünç alınan kitapları görüntüleyebilmesi bu akışta kurgulanır. Rapor ekranına yalnızca Admin rolü erişebilir; tablolar taslak niteliğindedir.

## U 01 Ay/Yıl Filtresi ve En Çok Okunanlar Listesi

RAPORLAMA EKRANI (AYLIK EN ÇOK OKUNANLAR)    Rol: Admin
Filtreler: Ay [ Kasım v ]  Yıl [ 2026 v ]   [ Raporu Getir ]
Rapor Listesi (Ödünç Sayısına Göre Azalan Sıralı):
- 1 | Kitap Adı 1 | Yazar A | Ödünç Sayısı: 18
- 2 | Kitap Adı 2 | Yazar B | Ödünç Sayısı: 12
- 3 | Kitap Adı 3 | Yazar C | Ödünç Sayısı: 7

Admin seçilen ay ve yıla ait kayıtları ödünç sayısına göre sıralı olarak (Kitap Adı, Yazar, Ödünç Sayısı) görüntüler.

## U 02 Boş Kayıt ve Yetki Kontrolü Durumu

RAPOR DURUM KONTROLÜ                        Rol: Admin
Seçili Dönem: Aralık 2026
Boş Kayıt Mesajı: "Bu ay için kayıt bulunamadı"
Yetki Durumu: Yalnızca Admin rolüne açık; yetkisiz rollerde erişim engellenir.

Seçilen ayda ödünç işlemi yoksa "Bu ay için kayıt bulunamadı" mesajı gösterilir; Admin dışındaki roller raporu görüntüleyemez.

## İşlem Sırası

Rapor ekranı açıldığında -> Kullanıcı rolünü ("Admin") doğrula
  -> Yetkisizse erişimi engelle -> Ay ve yıl seçimini al
  -> İlgili dönemi ödünç sayısına göre sıralı listele
  -> Kayıt yoksa -> "Bu ay için kayıt bulunamadı" mesajı göster

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Ay/yıl seçimine göre kitaplar ödünç sayısına göre sıralı listelenir | U 01 ve İşlem sırası | KS-20.1 / KS-20.2 |
| 2. Kayıt yoksa "Bu ay için kayıt bulunamadı" mesajı gösterilir | U 02 ve İşlem sırası | KS-20.2 / KS-20.3 |
| 3. Raporu yalnızca Admin rolü görüntüleyebilir | U 02 ve İşlem sırası | KS-20.1 / KS-20.3 |

## PO Kararları

Sprint 4 kapsam ve gereksinim dokümanlarına göre aşağıdaki kurallar esas alınır:

- Rapor ekranında yalnızca tanımlı özet/kayıt verileri gösterilir ve kapsam dışı alan eklenmez.
- Güncel kapsam ve öncelik kararları PO tarafından teyit edilir.
