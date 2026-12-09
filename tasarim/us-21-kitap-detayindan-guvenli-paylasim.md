# US 21 kitap detayından güvenli paylaşım ekranı ve işlem akışı

* **Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 09 Aralık 2026
* **Jira:** KKY-26 | **Sprint 4** | **2 SP**
* **Durum:** Devam Ediyor (Belge kontrolü ve inceleme için hazırlandı)

Öğrenci (Üye) olarak kitap detay ekranında yalnızca seçilen açık kitap adı ve yazar bilgisini içeren sınırlı kapsamda paylaşım yapma, paylaşım bağlantısı veya penceresini yalnızca kullanıcının açık onayıyla oluşturma ve harici sosyal medya hesabı bağlama, kişisel ortam açma ile kişisel veri (öğrenci ad-soyadı, öğrenci numarası, ödünç geçmişi) aktarımını yapmama bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek paylaşım veya harici hesap bağlantısı yoktur.

## P 01 Kitap detay ekranı ve paylaşım aksiyonu

KİTAP DETAY EKRANI    Rol: Öğrenci (Üye)
---------------------------------------------------------------
Kitap Adı: Örnek Kitap A
Yazarı: Örnek Yazar A
Durum Bilgisi: Raflarda / Açık Kitap Bilgisi
Aksiyon: [Paylaş]

Kitap detay ekranında Paylaş aksiyonu bulunur ve paylaşım öncesinde kullanıcıdan açık onay alınır (`US-21.1`).

## P 02 Açık onay penceresi ve paylaşım kapsamı

GÜVENLİ PAYLAŞIM ONAYI    Rol: Öğrenci (Üye)
---------------------------------------------------------------
Paylaşılacak İçerik Kapsamı:
 - Kitap Adı: Örnek Kitap A
 - Yazar: Örnek Yazar A
Aktarılmayacak Veriler: Öğrenci ad-soyadı, öğrenci numarası ve ödünç geçmişi dahil edilmez.
Onay: [Paylaşımı Onayla] [İptal]

Paylaşım içeriğinde yalnızca kitap adı ve yazar bilgisi yer alır; öğrenci bilgisi veya ödünç geçmişi aktarılmaz (`US-21.2`).

## P 03 Kapsam dışı / harici hesap kuralı

KAPSAM KISITLAMASI    Sistem Kuralı
---------------------------------------------------------------
Harici Sosyal Medya Hesabı Bağlama: Yok / Kapsam Dışı
Kişisel Ortam Açma / Kişisel Veri Aktarımı: Yapılmaz

Harici hesap bağlama ekranı bulunmaz; öğrenci ad-soyadı, öğrenci numarası ve ödünç geçmişi gibi veriler aktarılmaz (`US-21.3`).

## İşlem sırası

Kitap detay ekranında "Paylaş" seçildiğinde -> Kullanıcıdan açık onay al
  -> Açık onay verilirse -> Kapsamda ("Kitap Adı" + "Yazar") paylaşım içeriği oluştur; öğrenci ad-soyadı, numara veya ödünç geçmişi ekleme ve harici paylaşım tetikleme
  -> Kullanıcı onay vermezse -> Paylaşım içeriği oluşturma
  -> Harici hesap bağlama ekranı veya kişisel veri aktarımı -> Kapsam dışında tut ve yapma

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Kitap detay ekranında Paylaş aksiyonu bulunur ve paylaşım öncesinde kullanıcıdan açık onay alınır. | P 01 ve İşlem sırası | US-21.1 |
| 2. Paylaşım içeriğinde yalnızca kitap adı ve yazar bilgisi yer alır; öğrenci bilgisi veya ödünç geçmişi aktarılmaz. | P 02 ve İşlem sırası | US-21.2 |
| 3. Harici hesap bağlama ekranı bulunmaz; akış bağımsız kontrol senaryosuyla doğrulanır. | P 01, P 03 ve İşlem sırası | US-21.3 |
