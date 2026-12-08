# US 19 görevli ceza tahsilatı ve makbuz ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 08 Aralık 2026
**Jira:** KKY-17 | **Sprint 4** | **3 SP**
**Durum:** Belge kontrolü ve inceleme için hazırlandı.

Kütüphane görevlisi olarak, öğrencide bulunan kesinleşmiş gecikme cezalarını tahsil etmek ve makbuz oluşturmak, tahsilat tamamlandığında ceza durumunu "Ödendi" yapıp makbuz numarası, tarih, tutar ve işlemi yapan görevli bilgisini kaydetmek ve ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde uyarı göstermek bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek ödeme altyapısı veya canlı finansal entegrasyon yapılmaz.

## M 01 Ödenmemiş ceza listesi ve tahsilat ekranı

CEZA TAHSİLAT EKRANI            Rol: Görevli
Öğrenci: Örnek Öğrenci (20000001)
Kesinleşmiş / Ödenmemiş Cezalar:
- Ceza KC-101 | Kitap: Örnek Kitap A | Gecikme: 4 gün | Tutar: 20 TL | Durumu: Ödenmedi [Tahsil Et]

Ceza tahsilatı ve makbuz oluşturma işlemi, yalnızca "US-18 (KKY-16)" kapsamında kesinleşip açık görünen ceza kayıtları üzerinden gerçekleştirilebilir (`US-19.1`).

## M 02 Tahsilat onayı ve makbuz kaydı

TAHSİLAT ONAYI VE MAKBUZ KAYDI   Rol: Görevli
Makbuz No: MKZ-2026-0014    Öğrenci: Örnek Öğrenci (20000001)
Tahsil Edilen Tutar: 20 TL    Ödeme Tarihi: 08.12.2026
İşlemi Yapan Görevli: Görevli 1    Ceza Durumu: Ödendi

Tahsilat onaylandığında ilgili cezanın durumu "Ödendi" olarak güncellenir; makbuz numarası, tarih, tutar ve işlemi yapan görevli bilgisi zorunlu olarak kaydedilir (`US-19.2`).

## M 03 Yeni ödünç öncesi ödenmemiş ceza uyarısı

YENİ ÖDÜNÇ ÖNCESİ CEZA UYARISI   Rol: Görevli
Öğrenci: Örnek Öğrenci 2 (20000002) | İstenen İşlem: Yeni Kitap Ödünç Verme
Ödenmemiş Ceza Durumu: Mevcut (Açık Kayıt Var)
Uyarı Mesajı: "Öğrencide ödenmemiş gecikme cezası bulunmaktadır. Yeni ödünç verilmeden önce ceza tahsil edilmelidir."

Sistemde ödenmemiş gecikme cezası bulunan bir öğrenci için yeni ödünç alınmak istendiğinde görevliye uyarı mesajı gösterilir (`US-19.3`).

## İşlem sırası

Tahsilat / Ödünç ekranı açıldığında -> Öğrencide kesinleşmiş/ödenmemiş cezaları kontrol et
  -> Ödenmemiş ceza varsa ve yeni ödünç isteniyorsa -> Uyarı göster, yeni ödünç işlemini beklet
  -> Tahsilat onaylandığında -> Ceza durumunu "Ödendi" yap; makbuz numarası, tarih, tutar ve işlemi yapan görevli bilgisini kaydet

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Öğrencinin bulunduğu cezalar tahsilat ekranında listelenebilmelidir | M 01 ve İşlem sırası | US-19.1 |
| 2. Tahsilat tamamlandığında ceza durumu "Ödendi" olur ve makbuz numarası, tarih, tutar ve işlemi yapan görevli kaydedilebilmelidir | M 02 ve İşlem sırası | US-19.2 |
| 3. Ödenmemiş cezası olan öğrencide yeni ödünç verilmek istendiğinde sistem uyarı göstermelidir | M 03 ve İşlem sırası | US-19.3 |
