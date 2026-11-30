# US 20 en çok ödünç alınan kitaplar raporu ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 30 Kasım 2026
**Jira:** KKY-18 | **Sprint 4** | **5 SP**
**Durum:** Sprint 4 kapsamında güncellendi; rapor erişimi yalnızca yönetici rolüne aittir, inceleme ve ürün onayı bekleniyor.

Seçilen ay ve yıl filtresine göre kütüphanede en çok ödünç alınan kitapların **Kitap Adı**, **Yazar** ve **Ödünç Sayısı** sıralamasıyla raporlanması bu akışta gösterilir. Rapor ekranına erişim yalnızca **Yönetici** rolüne aittir; diğer roller yetkisiz erişim uyarısı alır. Tablolar çalışan uygulama ekranı değildir; raporlama kurallarını netleştirmek için hazırlanmıştır.

## U 01 Yönetici erişimi ve ay/yıl filtreleme ekranı

EN ÇOK ÖDÜNÇ ALINAN KİTAPLAR RAPORU     Rol: Yönetici
Filtreler: Ay: [ Kasım v ]   Yıl: [ 2026 v ]   [ Raporu Getir ]

Yönetici rapora girer, ay ve yıl seçimini yapar ve raporu getirir. Yönetici dışındaki bir kullanıcı erişmeye çalıştığında erişim engellenir ve yetki uyarısı gösterilir.

## U 02 Ödünç sayısına göre sıralı rapor tablosu

DÖNEM RAPORU (KASIM 2026)               Rol: Yönetici
Sıra | Kitap Adı              | Yazar          | Ödünç Sayısı
1    | Örnek Kitap 1          | Yazar A        | 18
2    | Örnek Kitap 2          | Yazar B        | 14
3    | Örnek Kitap 3          | Yazar C        | 9

Seçilen ay ve yıla ait kayıtlar **Ödünç Sayısı** azalan sıraya göre listelenir; her satırda **Kitap Adı**, **Yazar** ve **Ödünç Sayısı** yer alır.

## U 03 Boş sonuç ve yetkisiz erişim durumu

RAPOR DURUM BİLGİSİ                     Rol: Sistem
- Seçilen ay/yıl için ödünç kaydı yoksa: "Seçilen ay ve yıl için ödünç kaydı bulunamadı."
- Yönetici dışı kullanıcı girişinde: "Bu rapora erişim yalnızca Yönetici rolüne aittir."

Seçilen dönemde veri yoksa liste boş kalır ve bilgilendirme mesajı gösterilir; yetkisiz rolde rapor verisi görüntülenmez.

## İşlem sırası

Rapor ekranı açıldığında -> Kullanıcı rolünün Yönetici olduğunu doğrula
  -> Yönetici değilse -> Yetki uyarısı göster ve rapor verisini gizle
  -> Yönetici ise -> Ay ve yıl filtresini seç -> Raporu Getir işlemini çalıştır
  -> Kayıt varsa -> Kitap Adı, Yazar ve Ödünç Sayısı sütunlarıyla çoktan aza sıralı tabloyu göster
  -> Kayıt yoksa -> Seçilen ay ve yıl için kayıt bulunamadığını bildir

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Rapor ay ve yıl filtresine göre çalışır | U 01 ve İşlem sırası | KS-20.1 |
| 2. Liste Kitap Adı, Yazar ve Ödünç Sayısı ile sıralanır | U 02 ve İşlem sırası | KS-20.2 |
| 3. Rapor yalnızca Yönetici rolüne açıktır | U 01, U 03 ve İşlem sırası | KS-20.3 |
| 4. Kayıt bulunmayan dönemde boş sonuç mesajı verilir | U 03 ve İşlem sırası | KS-20.4 |

## PO kararları

Sprint 4 kapsam ve gereksinim dokümanlarına göre aşağıdaki kurallar esas alınır:

- En çok ödünç alınan kitaplar raporu ay ve yıl bazında filtrelenir.
- Rapor çıktısında Kitap Adı, Yazar ve Ödünç Sayısı bilgileri sıralı biçimde yer alır.
- Rapor erişimi yalnızca Yönetici rolüyle sınırlandırılır.

[Kontrol senaryoları](../test/README.md) · [Gereksinimler](../docs/gereksinimler)
