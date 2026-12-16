# US 20 admin aylık en çok okunanlar raporu ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 08 Aralık 2026
**Jira:** KKY-18 | **Sprint 4** | **5 SP**
**Durum:** Belge kontrolü ve inceleme için hazırlandı.

Sistem yöneticisi (Admin) olarak aylık en çok ödünç alınan kitapların raporunu görüntülemek, seçilen ay ve yıla göre en çok ödünç alınan kitapları ödünç sayısına göre azalan sırada (Kitap Adı, Yazar, Ödünç Sayısı) listelemek ve kayıt bulunamayan dönemlerde bilgilendirme mesajı göstermek bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek rapor sorgusu veya canlı veri çekimi yapılmaz.

## R 01 Ay/yıl filtresi ve en çok okunanlar listesi ekranı

AYLIK EN ÇOK OKUNANLAR RAPORU    Rol: Yönetici (Admin)
Dönem Seçimi: Ay [Kasım] | Yıl [2026] [Rapor Oluştur]

| Sıra | Kitap Adı | Yazar Adı | Ödünç Sayısı |
| :--- | :--- | :--- | :--- |
| 1 | Örnek Kitap A | Örnek Yazar A | 12 |
| 2 | Örnek Kitap B | Örnek Yazar B | 8 |

Rapor ekranına yalnızca "Admin" rolüne sahip kullanıcılar erişebilir; "Öğrenci" ve "Kütüphane Görevlisi" rollerinde erişim engellenir (`US-20.1`). Seçilen ay ve yıla göre en çok ödünç alınan kitaplar ödünç sayısına göre azalan sırada listelenir ve her satırda kitap adı, yazar ve toplam ödünç sayısı gösterilir (`US-20.2`).

## R 02 Kayıt bulunmama durumu

AYLIK EN ÇOK OKUNANLAR RAPORU    Rol: Yönetici (Admin)
Dönem Seçimi: Ay [Aralık] | Yıl [2026] [Rapor Oluştur]

Bilgi Mesajı: "Bu ay için kayıt bulunamadı"

Seçilen ay ve yıl aralığında herhangi bir ödünç işlemi bulunmazsa tablo yerine standart olarak "Bu ay için kayıt bulunamadı" mesajı gösterilir (`US-20.3`).

## İşlem sırası

Rapor ekranı açıldığında -> Kullanıcı rolünü kontrol et (yalnızca Admin erişebilir; Öğrenci ve Kütüphane Görevlisi engellenir)
  -> Seçilen ay ve yıla göre ödünç alınan kitap kayıtlarını kontrol et
  -> Kayıt varsa -> Ödünç sayısına göre azalan sırada listele (Kitap Adı, Yazar, Ödünç Sayısı)
  -> Kayıt yoksa -> Tablo yerine "Bu ay için kayıt bulunamadı" mesajını göster

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Yöneticisi ay ve yıl seçerek raporu görüntüleyebilmelidir | R 01 ve İşlem sırası | US-20.1 |
| 2. Seçilen ay ve yıla göre en çok ödünç alınan kitaplar ödünç sayısına göre sıralı listelenmelidir (Kitap Adı, Yazar, Ödünç Sayısı) | R 01 ve İşlem sırası | US-20.2 |
| 3. Rapor yoksa yönetici makul bilgi görebilmelidir ("Bu ay için kayıt bulunamadı") | R 02 ve İşlem sırası | US-20.3 |

