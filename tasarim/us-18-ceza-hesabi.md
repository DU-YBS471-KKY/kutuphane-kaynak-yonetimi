# US-18: Gecikmeli İade Otomatik Ceza Hesaplama Ekranı ve İşlem Akışı

- **Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 05 Aralık 2026
- **Jira:** `KKY-18` | **Üst Öğe / Epic:** `KKY-14 Ceza ve Rapor` | **Sprint:** `KKY Sprint 4` | **Story Points:** `5 SP`
- **Durum:** Sprint 4 kapsamında hazırlandı; inceleme ve ürün onayı bekliyor.

İade işlemi sırasında son iade tarihi geçmiş kitaplar için gecikme gününe göre otomatik ceza tutarı hesaplar ve aşağıdaki ekran/akışlarla gösterir. Tablolar çalışan uygulama ekranı değildir; iade ve ceza hesabı kurallarını netleştirmek için hazırlanmıştır.

## AA-18.1 İade Kontrolü ve Ceza Hesaplama Özeti

İADE VE CEZA HESAPLAMA         Durum: Görevli / Sistem
Kitap: Örnek Kitap A           Son İade Tarihi: 20.11.2026
İade Tarihi: 25.11.2026        Gecikme Süresi: 5 gün
Günlük Ceza Tutarı: 5 TL       Hesaplanan Ceza: 25 TL

Son iade tarihi geçtiği kayıtlarda gecikme süresi (`"İade tarihi - Son iade tarihi"`, gün bazında) bulunur ve günlük ceza tutarıyla çarpılır (`"5 gün × 5 TL = 25 TL"`).

## AA-18.2 Zamanında veya Erken İade (Ceza Oluşmama Durumu)

İADE VE CEZA HESAPLAMA         Durum: Görevli / Sistem
Kitap: Örnek Kitap B           Son İade Tarihi: 30.11.2026
İade Tarihi: 30.11.2026        Gecikme Süresi: 0 gün
Günlük Ceza Tutarı: 5 TL       Hesaplanan Ceza: 0 TL

Kitap son iade tarihinde veya öncesinde iade ediliyorsa gecikme günü `"0"` sayılır ve ceza oluşmaz (`"0 TL"`).

## AA-18.3 İade Anında Cezanın Kesinleşmesi ve Öğrenci Hesabına Yansıması

CEZA KAYIT ÖZETİ               Öğrenci: Örnek Öğrenci (20000001)
Referans İşlem Kodu: #102      Kitap: Örnek Kitap A
Ceza Tutarı: 25 TL             Ceza Durumu: Kesinleşti - Ceza Mevcut
Güncel Bakiyesi Tablosu (US-19) ekranında görüntülenebilmelidir.

Kitap iade edildiğinde hesaplanan ceza tutarı kesinleşir ve öğrencinin hesabında görünür hale gelir. Böylece sonraki adımdaki tahsilat ve makbuz akışı (`"US-19"` / `"KKY-17"`) bu kesinleşen tutar üzerinden ilerler.

## AA-18.4 İşlem Sırası

İade kaydı tetiklendiğinde -> Son iade tarihi ile iade tarihini karşılaştır
  -> İade tarihi ve Son iade tarihi eşit: Fark/Gecikme = 0 gün, Ceza = 0 TL (ceza kaydı oluşmaz)
  -> Geçmiş: Gecikme gününü hesapla -> Günlük ceza tutarı ile çarp -> Kesinleşen cezayı öğrenci hesabına yaz

| Kabul Kriteri veya Kapsam Kuralı | Davranış Kanıtı | Kontrol Kaydı |
| :--- | :--- | :--- |
| 1. Son iade tarihinde veya öncesinde iade edilen kitapta ceza oluşmaz | AA-18.2 ve İşlem sırası | `KS-18.1` |
| 2. Gecikme gününe göre otomatik ceza hesaplanır | AA-18.1 ve İşlem sırası | `KS-18.2` |
| 3. İade sonrası ceza kesinleşir ve öğrenci hesabında görünür | AA-18.3 ve İşlem sırası | `KS-18.3` / `KS-18.4` |

## AA-18.5 PO Kuralları

Sprint 4 kapsam ve gereksinim dokümanlarına göre aşağıdaki kurallar esas alınır:

- Son iade tarihinde veya öncesinde yapılan iadelerde ceza tutarı oluşmaz (`"0"` geçerlidir, `"0"` ceza).
- İade tarihi geçmiş kayıtlarda gecikme günü ile günlük ceza tutarı çarpılarak ceza hesaplanır ve iade sonunda öğrenci hesabına yansır.

[Kontrol senaryoları](./us-18-21-ekran-ve-senaryolar.md) | [Gereksinimler](./enas-us-18-21-hazirlik.md)

---
