# US 18 gecikmeli iade ceza hesabı ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 08 Aralık 2026
**Jira:** KKY-16 | **Sprint 4** | **5 SP**
**Durum:** Belge kontrolü ve inceleme için hazırlandı.

İade tarihi geçen kitaplar için gecikme günü ve ceza tutarının hesaplanması, iade durumu ile zamanında iade kuralının uygulanması bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek veritabanı veya canlı hesap tetikleyicisi değildir.

## C 01 Gecikmeli veya iade edilmiş kitap ceza hesabı

GECİKME CEZA HESAPLAMA         Durum: Görevli / Sistem
Referans Tarihi: 08.12.2026    Öğrenci: Örnek Öğrenci (200000001)
Kitap: Örnek Kitap A           Ödünç Tarihi: 20.11.2026
Son İade Tarihi: 30.11.2026   Durum: İade Edildi / Gecikmeli (8 gün gecikme)
Günlük Ceza Tutarı: [Kurala Göre] | Hesaplanan Ceza: [8 x Günlük Ceza]

İade tarihi geçen ödünç kayıtları için gecikme günü sistem tarafından otomatik hesaplanır ve ceza tutarı gecikme günü ile yürürlükteki kuralda tanımlanan günlük ceza tutarının çarpımıyla belirlenir (`US-18.1`, `US-18.2`).

## C 02 Zamanında veya erken iade ceza durumu

CEZA KONTROLÜ                  Durum: Görevli / Sistem
Kitap: Örnek Kitap B           Ödünç Tarihi: 25.11.2026
Son İade Tarihi: 10.12.2026   İade Tarihi: 08.12.2026 (İade tarihinden önce)
Ceza Durumu: Ceza Oluşmaz

İade tarihinden önce veya o gün iade edilen kitap için ceza oluşmaz (`US-18.4`).

## C 03 Ceza kaydının öğrenci hesabında görünmesi

CEZA KAYIT ÖZETİ               Durum: Sistem
Öğrenci: Örnek Öğrenci (200000001)
Kitap: Örnek Kitap A           Ceza Tutarı: [Hesaplanan Tutar]
Kayıt Durumu: Kesinleşti / Öğrenci Hesabında Görünüyor | İşlem Tarihi: 08.12.2026

Kitap iade edildiğinde ceza tutarı kesinleşir ve öğrencinin hesabında görünür (`US-18.3`).

## İşlem sırası

İade veya ceza kontrolü açıldığında -> İade tarihi geçen kayıtlar için gecikme gününü sistem tarafından otomatik hesapla
  -> Hesaplanan gecikme günü ile günlük ceza tutarını çarparak ceza tutarını belirle
  -> İade tarihinden önce veya o gün iade edilen kitaplar için ceza oluşturma
  -> Kitap iade edildiğinde ceza tutarını kesinleştir ve öğrencinin hesabında göster

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. İade tarihi geçen her ödünç kaydı için gecikme günü otomatik hesaplanır | C 01 ve İşlem sırası | US-18.1 |
| 2. Ceza tutarı, gecikme günü ile yöneticinin belirlediği günlük ceza tutarının çarpımıdır | C 01 ve İşlem sırası | US-18.2 |
| 3. Kitap iade edildiğinde ceza tutarı kesinleşir ve öğrencinin hesabında görünür | C 03 ve İşlem sırası | US-18.3 |
| 4. İade tarihinden önce veya o gün iade edilen kitap için ceza oluşmaz | C 02 ve İşlem sırası | US-18.4 |

