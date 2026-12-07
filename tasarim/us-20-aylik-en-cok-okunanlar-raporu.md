# US 20 admin aylık en çok okunanlar raporu ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 07 Aralık 2026
**Jira:** KKY-18 | **Sprint 4** | **5 SP**
**Durum:** Belge kontrolü ve inceleme için hazırlandı.

Yöneticinin (Admin) ay ve yıl seçerek aylık en çok ödünç alınan kitapların raporunu görüntülemesi, sonuçların ödünç sayısına göre azalan sırada (Kitap Adı, Yazar, Ödünç Sayısı) listelenmesi, yetkisiz rollerin erişiminin engellenmesi ve kayıt bulunmayan dönemlerde bilgilendirme mesajı gösterilmesi bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek rapor sorgusu veya canlı veri çekimi yapılmaz.

## R 01 Ay/yıl filtresi ve en çok okunanlar listesi ekranı

AYLIK EN ÇOK OKUNANLAR RAPORU     Rol: Yönetici (Admin)
Dönem Seçimi: Ay [Kasım] | Yıl [2026]   [Rapor Oluştur]

Sıra | Kitap Adı      | Yazar Adı      | Ödünç Sayısı
1    | Örnek Kitap A  | Örnek Yazar A  | 12
2    | Örnek Kitap B  | Örnek Yazar B  | 8

Rapor ekranına yalnızca "Admin" rolüne sahip kullanıcılar erişebilir; "Öğrenci" ve "Kütüphane Görevlisi" rollerinde erişim engellenir (US-20.1). Seçilen ay ve yıla göre en çok ödünç alınan kitaplar ödünç sayısına göre çoktan aza (azalan sırada) listelenir ve her satırda kitap adı, yazar adı ve ödünç sayısı gösterilir (US-20.2).

## R 02 Kayıt bulunmama durumu

AYLIK EN ÇOK OKUNANLAR RAPORU     Rol: Yönetici (Admin)
Dönem Seçimi: Ay [Aralık] | Yıl [2026]  [Rapor Oluştur]

Bilgi Mesajı: "Bu ay için kayıt bulunamadı"

Seçilen ay ve yıl aralığında herhangi bir ödünç işlemi bulunmazsa tablo yerine standart olarak "Bu ay için kayıt bulunamadı" mesajı gösterilir (US-20.3).

## İşlem sırası

Rapor ekranı açıldığında -> Kullanıcı rolünü kontrol et (yalnızca Admin erişebilir; Öğrenci ve Kütüphane Görevlisi engellenir)
  -> Ay ve yıl seçilip rapor oluşturulduğunda -> Seçilen döneme ait ödünç kayıtlarını kontrol et
  -> Kayıt varsa -> Ödünç sayısına göre azalan sırada listele (Kitap Adı, Yazar Adı, Ödünç Sayısı)
  -> Kayıt yoksa -> Tablo yerine "Bu ay için kayıt bulunamadı" mesajını göster

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Yönetici ay ve yıl seçerek raporu görüntüler; yalnızca Admin rolü erişir | R 01 ve İşlem sırası | KS-20-01 |
| 2. Seçilen ay ve yıla göre kitaplar ödünç sayısına göre azalan sırada (Kitap Adı, Yazar, Ödünç Sayısı) listelenir | R 01 ve İşlem sırası | KS-20-01 |
| 3. Rapor yoksa "Bu ay için kayıt bulunamadı" mesajı gösterilir | R 02 ve İşlem sırası | KS-20-02 |

[Kontrol senaryoları](../test/us-20-kontrol.md) · [Gereksinimler](../docs/gereksinimler)
```[cite: 8, 9]
