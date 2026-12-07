# US 18 gecikmeli iade ceza hesabı ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 07 Aralık 2026
**Jira:** KKY-16 | **Sprint 4** | **5 SP**
**Durum:** Belge kontrolü ve inceleme için hazırlandı.

İade tarihi geçen kitaplar için gecikme günü ve ceza tutarının hesaplanması, süresi içinde veya erken iadede ceza oluşmaması ve doğrudan öğrenci adına kayıtlı olmayan dolaylı kitap kayıtlarının hesaba dahil edilmemesi bu akışta gösterilir. Ekranlar taslak niteliğindedir; çalışan uygulama ekranı ve canlı ceza kaydı tetikleyicisi değildir.

## C 01 Gecikmeli veya iade edilmemiş kitap ceza hesabı

İADE VE CEZA HESAPLAMA          Durum: Görevli / Sistem
Referans Tarih: 05.12.2026      Öğrenci: Örnek Öğrenci (200000001)
Kitap: Örnek Kitap A            Ödünç Tarihi: 15.11.2026
Son İade Tarihi: 30.11.2026     Durum: Henüz İade Edilmedi (5 gün gecikme)
Günlük Ceza Tutarı: [Kurala Göre]  Hesaplanan Ceza: [5 gün x Günlük Ceza]

İade tarihi geçmiş ancak henüz iade edilmemiş veya gecikmeli iade edilmiş kitaplarda gecikme günü hesaplanır ve günlük ceza tutarıyla çarpılır (US-18.1, US-18.2). Öğrencinin doğrudan kendi adına kayıtlı olmayan dolaylı kitap ödünç/iade kayıtları bu hesaba dahil edilmez.

## C 02 Süresinde iade veya sıfır tutar / kapalı kayıt durumu

İADE VE BORÇ KONTROLÜ            Durum: Görevli / Sistem
Kitap: Örnek Kitap B            Ödünç Tarihi: 20.11.2026
İade Tarihi: 04.12.2026         Durum: Süresinde İade Edildi (0 gün gecikme)
Hesaplanan Ceza: 0 TL           Bakiye Borç: 0 TL (Açık Borç Yok)

Son iade tarihinde veya öncesinde iade edilen kitaplarda ceza oluşmaz ve sonuç 0 olur (US-18.3). İade edilmiş ve ödenmiş/kapanmış ya da iade tutarı sıfır olan kayıtlarda bakiye borç görünmez.

## C 03 Ceza kaydının öğrenci hesabına yansıması

CEZA KAYDI ÖZETİ                Durum: Sistem
Öğrenci: Örnek Öğrenci (200000001)
Kitap: Örnek Kitap A            Ceza Tutarı: [Hesaplanan Tutar]
Kayıt Durumu: Açık Kayıt / Ödenmedi  İşlem Kaydı: 05.12.2026

Kitap iade edildiğinde veya gecikme hesaplandığında tutar kaydedilir ve öğrencinin hesabında açık kayıt olarak işlenir (US-18.4).

## İşlem sırası

İade veya ceza kontrolü açıldığında -> Öğrencinin doğrudan adına kayıtlı kayıtları incele (dolaylı kayıtları hariç tut)
  -> Son iade tarihi <= iade/referans tarihi ve gecikme > 0 ise -> Gecikme gününü bul -> Günlük ceza tutarıyla çarp -> Açık ceza kaydı oluştur
  -> Süresinde/erken iade veya gecikme günü = 0 ya da iade tutarı = 0 ise -> Ceza oluşmasın (0), bakiye borç gösterme
  -> İade edilmiş ve ödenmiş/kapanmış kayıtlarda -> Açık borç görünmesin

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Gecikmeli/iade edilmemiş doğrudan kayıtta gecikme ve ceza hesabı; dolaylı kayıtların hariç tutulması | C 01 ve İşlem sırası | KS-18-01 |
| 2. Süresinde iadede gecikme cezası oluşmaması | C 02 ve İşlem sırası | KS-18-02 |
| 3. İade edilmiş/ödenmiş/kapanmış veya sıfır tutarlı kayıtlarda ceza netleşmesi ve bakiye borç görünmemesi | C 02, C 03 ve İşlem sırası | KS-18-03 |

[Kontrol senaryoları](../test/us-18-kontrol.md) · [Gereksinimler](../docs/gereksinimler)
```[cite: 5, 6]
