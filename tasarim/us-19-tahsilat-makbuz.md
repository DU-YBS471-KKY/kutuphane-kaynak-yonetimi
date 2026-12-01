# US 19 ceza tahsilatı ve makbuz kaydı ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 30 Kasım 2026
**Jira:** KKY-17 | **Sprint 4** | **3 SP**
**Durum:** Sprint 4 kapsamında güncellendi; US-18 ceza hesabı kuralına dayanır, inceleme ve ürün onayı bekleniyor.

Öğrencinin hesabında kesinleşen gecikme cezalarının görevli tarafından tahsil edilmesi, ödenmemiş cezası bulunan öğrenciye yeni ödünç verilmeden önce uyarı gösterilmesi ve makbuz/durum kaydının tutulması bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek ödeme altyapısı veya canlı finansal entegrasyon yapılmaz.

## U 01 Ödenmemiş ceza listesi ve tahsilat ekranı

CEZA TAHSİLAT EKRANI           Durum: Görevli
Öğrenci: Örnek Öğrenci (200000001)
Aktif / Ödenmemiş Cezalar:
- Ceza #C-101 | Kitap: Örnek Kitap A | Gecikme: 5 gün | Tutar: 25 TL | Durum: Ödenmedi [Tahsil Et]

Görevli, öğrencinin ödenmemiş cezalarını görüntüler ve ilgili kayıt için **Tahsil Et** işlemini başlatır.

## U 02 Tahsilat onayı ve makbuz kaydı

TAHSİLAT ONAYI VE MAKBUZ KAYDI   Durum: Görevli
Makbuz No: MKZ-2026-0018        Öğrenci: Örnek Öğrenci (200000001)
Tahsil Edilen Tutar: 25 TL      Ödeme Yöntemi: Nakit (Kayıt Taslağı)
Ceza Durumu: Ödendi             İşlem Zamanı: 30.11.2026

Tahsilat onaylandığında ceza kaydı **Ödendi** durumuna geçer, makbuz numarası üretilir ve işlem kaydı oluşturulur.

## U 03 Yeni ödünç öncesi ödenmemiş ceza uyarısı

ÖDÜNÇ ÖNCESİ CEZA UYARISI        Durum: Sistem / Görevli
Öğrenci: Örnek Öğrenci (200000001)
Ödenmemiş Ceza: 25 TL (1 kayıt) | Yeni Ödünç İşlemi: Engellendi / Uyarı Verildi
Uyarı Mesajı: "Öğrencinin ödenmemiş cezası bulunmaktadır. Yeni ödünç verilmeden önce ceza tahsil edilmelidir."

Ödenmemiş cezası bulunan öğrenciye yeni ödünç verilmek istendiğinde sistem uyarı verir ve yeni ödünç işlemini durdurur. Ödenmemiş ceza hiç yoksa (`0 TL`) normal akış devam eder.

## İşlem sırası

Tahsilat / ödünç ekranı açıldığında -> Öğrencinin kesinleşmiş/ödenmemiş cezalarını kontrol et
  -> Ödenmemiş ceza varsa ve yeni ödünç isteniyorsa -> Uyarı göster ve yeni ödünç işlemini durdur
  -> Tahsil edilecek kayıt seçildiğinde -> Tahsilatı onayla -> Durumu "Ödendi" yap ve makbuz kaydı oluştur
  -> Tahsil edilecek borç yoksa -> İlgili bilgiyi göster ve tahsilat kaydı açma

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Kesinleşmiş cezalar listelenir ve tahsilatla "Ödendi" olur | U 01, U 02 ve İşlem sırası | KS-19.1 |
| 2. Tahsilat sonrası makbuz/işlem kaydı tutulur | U 02 ve İşlem sırası | KS-19.2 |
| 3. Ödenmemiş cezası olan öğrenciye yeni ödünç verilmeden önce uyarı verilir | U 03 ve İşlem sırası | KS-19.3 |

## PO kararları

Sprint 4 kapsam ve gereksinim dokümanlarına göre aşağıdaki kurallar esas alınır:

- Tahsilat akışı US-18 ile kesinleşen ceza tutarlarına dayanır.
- Ödenmemiş cezası bulunan öğrenciye yeni ödünç verilmeden önce uyarı gösterilir.
- Tahsilat tamamlandığında ceza durumu güncellenir ve makbuz kaydı saklanır.

[Kontrol senaryoları](../test/README.md) · [Gereksinimler](../docs/gereksinimler)
