# US 19 ceza tahsilatı ve makbuz kaydı ekranı ve işlem akışı


* **Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 09 Aralık 2026
* **Jira:** KKY-17 | **Sprint 4** | **3 SP**
* **Durum:** Devam Ediyor (Belge kontrolü ve inceleme için hazırlandı)

Öğrencide bulunan kesinleşmiş gecikme cezalarının tahsilat ekranında listelenmesi, tahsilat tamamlandığında ceza durumunun "Ödendi" olarak güncellenip makbuz numarası, tarih, tutar ve işlemi yapan görevli bilgilerinin kaydedilmesi ve ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde uyarı gösterilmesi bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek ödeme altyapısı veya canlı finansal entegrasyon yapılmaz.

## M 01 Ödenmemiş ceza listesi ve tahsilat ekranı

CEZA TAHSİLAT EKRANI    Durum: Görevli
---------------------------------------------------------------
Öğrenci: Örnek Öğrenci (20000001)
Kesinleşmiş / Ödenmemiş Cezalar:
 - Ceza KC-101 | Kitap: Örnek Kitap A | Tutar: 24 TL | Durum: Ödenmedi [Tahsil Et]

Ceza tahsilatı ve makbuz oluşturma işlemi, yalnızca "US-18 (KKY-16)" kapsamında kesinleşip açık görünen ceza kayıtları üzerinden gerçekleştirilebilir (`US-19.1`).

## M 02 Tahsilat onayı ve makbuz kaydı

TAHSİLAT ONAYI VE MAKBUZ KAYDI    Durum: Görevli
---------------------------------------------------------------
Makbuz No: MKB-2026-0014    Öğrenci: Örnek Öğrenci (20000001)
Tahsil Edilen Tutar: 24 TL    İşlem Tarihi: 09.12.2026
İşlemi Yapan Görevli: Görevli 1    Ceza Durumu: Ödendi

Tahsilat onaylandığında ilgili cezanın durumu "Ödendi" olarak güncellenir; makbuz numarası, tarih, tutar ve işlemi yapan görevli bilgisi zorunlu olarak kaydedilir (`US-19.2`).

## M 03 Yeni ödünç öncesi ödenmemiş ceza uyarısı

YENİ ÖDÜNÇ ÖNCESİ CEZA UYARISI    Durum: Sistem / Görevli
---------------------------------------------------------------
Öğrenci: Örnek Öğrenci 2 (20000002) | İstenen İşlem: Yeni Kitap Ödünç Verme
Ödenmemiş Ceza Durumu: Mevcut (Açık Kayıt Var)
Uyarı Mesajı: "Öğrencide ödenmemiş gecikme cezası bulunmaktadır; yeni ödünç verilmeden önce ceza tahsil edilmelidir."

Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç alınmak istendiğinde görevliye uyarı mesajı gösterilir (`US-19.3`).

## İşlem sırası

Tahsilat / ödünç ekranı açıldığında -> Öğrencide US-18 kapsamında kesinleşip açık görünen cezaları listele
  -> Tahsilat onaylandığında ceza durumunu "Ödendi" yap ve makbuz numarası, tarih, tutar ile görevli bilgisini kaydet
  -> Ödenmemiş gecikme cezası bulunan öğrenci için yeni ödünç istendiğinde görevliye uyarı mesajı göster

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Öğrencide bulunduğu cezalar tahsilat ekranında listelenebilmelidir | M 01 ve İşlem sırası | US-19.1 |
| 2. Tahsilat tamamlandığında ceza durumu "Ödendi" olur ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydedilebilmelidir | M 02 ve İşlem sırası | US-19.2 |
| 3. Ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde sistem uyarı göstermelidir | M 03 ve İşlem sırası | US-19.3 |


