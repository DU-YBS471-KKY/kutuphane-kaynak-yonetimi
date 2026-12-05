# US-19: Ceza Tahsilatı ve Makbuz Kaydı Ekranı ve İşlem Akışı

- **Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 05 Aralık 2026
- **Jira:** `KKY-17` | **Üst Öğe / Epic:** `KKY-14 Ceza ve Rapor` | **Sprint:** `KKY Sprint 4` | **Story Points:** `3 SP`
- **Durum:** Sprint 4 kapsamında hazırlandı; inceleme ve ürün onayı bekliyor.

Öğrencinin hesabında kesinleşen gecikme cezalarını görevli tarafından tahsil edilmesi, ödenmemiş cezası bulunan öğrencide yeni ödünç verilmesinde sistem uyarı göstermesi ve makbuz/işlem kaydının tutulmasını bu akışla gösterir. Kurallar taslak niteliğindedir; gerçek ödeme altyapısı veya canlı finansal entegrasyon yapılmaz.

## AA-19.1 Ödenmemiş Ceza Listesi ve Tahsilat Ekranı

CEZA TAHSİLAT PANELİ           Durum: Görevli
Öğrenci: Örnek Öğrenci (20000001)
Açık / Ödenmemiş Cezalar:
Ceza #C-101 | Kitap: Örnek Kitap A | Gecikme: 5 gün | Tutar: 25 TL | Durum: Ödenmedi [Tahsil Et]

Görevli, öğrencinin ödenmemiş cezalarını görüntüler ve ilgili kayıt için `"Tahsil Et"` eylemini başlatır.

## AA-19.2 Tahsilat Onayı ve Makbuz Kaydı

TAHSİLAT ONAY VE MAKBUZ KAYDI   Durum: Görevli
Makbuz No: MKZ-2026-0010       Öğrenci: Örnek Öğrenci (20000001)
Tahsil Edilen Tutar: 25 TL     Ödeme Yöntemi: Nakit (Kayıt Taslağı)
Ceza Durumu: Ödendi            İşlem Zamanı: 30.11.2026

Tahsilat onaylandığında ceza kaydı `"Ödendi"` durumuna geçer, makbuz numarası üretilir ve işlem kaydı oluşturulur.

## AA-19.3 Yeni Ödünç İşleminde Ödenmemiş Ceza Uyarısı

YENİ ÖDÜNÇ CEZA UYARISI         Durum: Sistem / Görevli
Öğrenci: Örnek Öğrenci (20000001)
Ödenmemiş Ceza: 25 TL (1 kayıt) | Yeni Ödünç Talebi: PageClientA / Uyarı Verildi
Uyarı Mesajı: "Öğrencinin ödenmemiş cezası bulunmaktadır. Yeni ödünç vermeden önce ceza tahsil edilmelidir."

Ödenmemiş cezası bulunan öğrenciye yeni ödünç verilmek istendiğinde sistem uyarı verir ve yeni ödünç işlemini durdurur. Ödenmemiş ceza borç yoksa (`"0 TL"`) normal akış devam eder.

## AA-19.4 İşlem Sırası

Tahsilat / Ödünç ekranı açıldığında -> Öğrencinin hesabındaki ödenmemiş cezalarını kontrol et
  -> Ödenmemiş ceza varsa ve yeni ödünç isteniyorsa -> Uyarı göster ve yeni ödünç işlemini durdur
  -> Tahsil edilmek istenen kayıt seçildiğinde -> Tahsilatı onayla -> Durumu `"Ödendi"` yap ve makbuz kaydı oluştur
  -> Tahsil edilmek istenen kayıt yoksa -> `"İlgili kayıt bulunamadı"` göster ve tahsilat kaydı açma

| Kabul Kriteri veya Kapsam Kuralı | Davranış Kanıtı | Kontrol Kaydı |
| :--- | :--- | :--- |
| 1. Görevlide cezalar listelenir ve tahsilatla `"Ödendi"` olur | AA-19.1 ve AA-19.2 İşlem sırası | `KS-19.1` |
| 2. Tahsilat sonrası makbuz/işlem kaydı tutulur | AA-19.2 ve İşlem sırası | `KS-19.2` |
| 3. Ödenmemiş cezası olan öğrenciye yeni ödünç verilirken uyarı verilir | AA-19.3 ve İşlem sırası | `KS-19.3` |

## AA-19.5 PO Kuralları

Sprint 4 kapsam ve gereksinim dokümanlarına göre aşağıdaki kurallar esas alınır:

- Tahsilat akışı US-18 ile kesinleşen ceza tutarlarına dayanır.
- Ödenmemiş cezası bulunan öğrenciye yeni ödünç verilmeden önce uyarı gösterilir.
- Tahsilat tamamlandığında ceza durumu güncellenir ve makbuz kaydı saklanır.

[Kontrol senaryoları](./us-18-21-ekran-ve-senaryolar.md) | [Gereksinimler](./enas-us-18-21-hazirlik.md)
