# US 19 ceza tahsilatı ve makbuz kaydı ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 07 Aralık 2026
**Jira:** KKY-17 | **Sprint 4** | **3 SP**
**Durum:** Belge kontrolü ve inceleme için hazırlandı.

Öğrencide bulunan kesinleşmiş gecikme cezalarının tahsilat ekranında listelenmesi, görevli tarafından tahsil edilip makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydıyla "Ödendi" durumuna getirilmesi ve ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde uyarı gösterilmesi bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek ödeme altyapısı veya canlı finansal entegrasyon yapılmaz.

## U 01 Ödenmemiş ceza listesi ve tahsilat ekranı

CEZA TAHSİLAT EKRANI           Durum: Görevli
Öğrenci: Örnek Öğrenci (200000001)
Kesinleşmiş / Açık Cezalar:
- Ceza #C-101 | Kitap: Örnek Kitap A | Tutar: 25 TL | Durum: Ödenmedi [Tahsil Et]

Tahsilat ve makbuz oluşturma işlemi, yalnızca US-18 (KKY-16) kapsamında kesinleşip açık görünen ceza kayıtları üzerinden gerçekleştirilebilir (US-19.1).

## U 02 Tahsilat onayı ve makbuz kaydı

TAHSİLAT ONAYI VE MAKBUZ KAYDI   Durum: Görevli
Makbuz No: MKZ-2026-0018        Öğrenci: Örnek Öğrenci (200000001)
Tahsil Edilen Tutar: 25 TL      İşlem Tarihi: 05.12.2026
İşlemi Yapan Görevli: Görevli 1  Ceza Durumu: Ödendi

Tahsilat onaylandığında ilgili cezanın durumu "Ödendi" olarak güncellenir; makbuz numarası, tarih, tutar ve işlemi yapan görevli bilgisi zorunlu olarak kaydedilir (US-19.2).

## U 03 Yeni ödünç öncesi ödenmemiş ceza uyarısı

YENİ ÖDÜNÇ ÖNCESİ CEZA UYARISI   Durum: Sistem / Görevli
Öğrenci: Örnek Öğrenci 2 (200000002) | İstenen İşlem: Yeni Kitap Ödünç Verme
Ödenmemiş Ceza Durumu: Mevcut (Açık Ceza Kaydı Var)
Uyarı Mesajı: "Öğrencinin ödenmemiş gecikme cezası bulunmaktadır; yeni ödünç verilmeden önce ceza tahsil edilmelidir."

Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç alınmak istendiğinde görevliye uyarı mesajı gösterilir (US-19.3).

## İşlem sırası

Tahsilat / ödünç ekranı açıldığında -> Öğrencinin US-18 kapsamında kesinleşmiş/açık cezalarını kontrol et
  -> Tahsil edilecek açık kayıt seçildiğinde -> Tahsilatı kaydet -> Durumu "Ödendi" yap ve makbuz numarası, tarih, tutar ile görevli bilgisini kaydet
  -> Ödenmemiş cezası bulunan öğrenci için yeni ödünç isteniyorsa -> Görevliye uyarı mesajını göster

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Öğrencinin bulunduğu cezalar tahsilat ekranında listelenebilir | U 01 ve İşlem sırası | KS-19-01 |
| 2. Tahsilat tamamlandığında ceza durumu "Ödendi" olur ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydedilir | U 02 ve İşlem sırası | KS-19-01 |
| 3. Ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde sistem uyarı gösterir | U 03 ve İşlem sırası | KS-19-02 |

[Kontrol senaryoları](../test/us-19-kontrol.md) · [Gereksinimler](../docs/gereksinimler)
```[cite: 7, 8]
