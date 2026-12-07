# US 19 ceza tahsilatı ve makbuz kaydı ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 07 Aralık 2026
**Jira:** KKY-17 | **Sprint 4** | **3 SP**
**Durum:** Sprint 4 kapsamında güncellendi; US-18 ceza hesabı kuralına dayanır, bağımsız kontrol ve ürün onayı bekleniyor.

Öğrencinin hesabında kesinleşen gecikme cezalarının görevli tarafından tahsil edilmesi, ödenmemiş cezası bulunan öğrenciye yeni ödünç verilmeden önce uyarı gösterilip işlemin durdurulması ve makbuz/durum kaydının tutulması bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek ödeme altyapısı veya canlı finansal entegrasyon yapılmaz.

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

YENİ ÖDÜNÇ ÖNCESİ CEZA UYARISI   Durum: Sistem / Görevli
Öğrenci: Örnek Öğrenci (200000002) | İstenen Kitap: Örnek Kitap B
Açık Ceza Bakiyesi: 25 TL (1 kayıt) | İşlem Durumu: Engellendi (Başarısız Girişim)
Görülen Gösterge / Uyarı: "Öğrencinin 25 TL ödenmemiş cezası bulunmaktadır. Yeni ödünç verilmeden önce ceza tahsil edilmelidir."

Ödenmemiş cezası bulunan öğrenci (`200000002`) için yeni kitap ödünç verme girişimi yapıldığında sistem borç göstergesini ve uyarı mesajını ekrana getirir, yeni ödünç işlemini durdurur (beklenen sonuç: yeni ödünç kaydı oluşturulmaz, öğrenci önce ceza tahsilatına yönlendirilir). Ödenmemiş ceza hiç yoksa (`0 TL`) normal ödünç akışı devam eder; tahsilat ekranında açık borç yoksa tahsilat kaydı açılmaz.

## İşlem sırası

Tahsilat / ödünç ekranı açıldığında -> Öğrencinin kesinleşmiş/ödenmemiş cezalarını kontrol et
  -> Ödenmemiş ceza varsa ve yeni ödünç isteniyorsa -> Uyarı göstergesini göster, yeni ödünç girişimini durdur ve kayıt oluşturma
  -> Tahsil edilecek kayıt seçildiğinde -> Tahsilatı onayla -> Durumu "Ödendi" yap ve makbuz kaydı oluştur
  -> Tahsil edilecek borç yoksa -> İlgili bilgiyi göster ve tahsilat kaydı açma

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Kesinleşmiş cezalar listelenir ve tahsilatla "Ödendi" olur | U 01, U 02 ve İşlem sırası | KS-19-01 |
| 2. Tahsilat sonrası makbuz/işlem kaydı tutulur | U 02 ve İşlem sırası | KS-19-01 |
| 3. Ödenmemiş cezası olan öğrenciye yeni ödünç verilmeden önce uyarı verilir ve işlem durdurulur | U 03 ve İşlem sırası | KS-19-02 |
| Ek kontrol: Açık ceza borcu yokken tahsilat kaydı açılmaz | İşlem sırası | KS-19-03 |

## PO kararları

Sprint 4 kapsam ve gereksinim dokümanlarına göre aşağıdaki kurallar esas alınır:

- Tahsilat akışı US-18 ile kesinleşen ceza tutarlarına dayanır.
- Ödenmemiş cezası bulunan öğrenciye yeni ödünç verilmeden önce uyarı gösterilir ve yeni ödünç işlemi durdurulur.
- Tahsilat tamamlandığında ceza durumu güncellenir ve makbuz kaydı saklanır.

[Kontrol senaryoları](../test/us-19-kontrol.md) · [Gereksinimler](../docs/gereksinimler)
