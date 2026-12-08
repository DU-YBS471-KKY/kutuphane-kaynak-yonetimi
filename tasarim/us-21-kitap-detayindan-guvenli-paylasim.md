# US 21 kitap detayından güvenli paylaşım ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 08 Aralık 2026
**Jira:** KKY-26 | **Sprint 4** | **2 SP**
**Durum:** Belge kontrolü ve inceleme için hazırlandı.

Öğrenci (Üye) olarak kitap detay ekranında yalnızca seçilen açık kitap adı ve yazar bilgisini içeren sınırlı kapsamda paylaşım yapma, paylaşım bağlantısı veya penceresini yalnızca kullanıcının açık onayıyla oluşturma ve harici sosyal medya hesabı bağlama, kişisel ortam açma ile kişisel veri (öğrenci ad-soyadı, öğrenci numarası, ödünç geçmişi) aktarımını yapmama bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek paylaşım veya harici hesap bağlantısı yoktur.

## P 01 Kitap detay ekranı ve paylaşım aksiyonu

KİTAP DETAY EKRANI             Rol: Öğrenci (Üye)
Kitap Adı: Örnek Kitap A
Yazarı: Örnek Yazar A
Durum Bilgisi: Raflarda / Açık Kitap Bilgisi
Aksiyon: [Paylaş]

Paylaşım aksiyonu yalnızca açık "Kitap Adı" ve "Yazar" bilgisiyle sınırlandırılır; harici sosyal medya hesabı bağlama ve kişisel ortam açma özellikleri kapsam dışıdır ve ekranda yer almaz (`US-21.1`).

## P 02 Açık onay penceresi ve paylaşım kapsamı

GÜVENLİ PAYLAŞIM ONAYI          Rol: Öğrenci (Üye)
Paylaşılacak İçerik Kapsamı:
- Kitap Adı: Örnek Kitap A
- Yazar: Örnek Yazar A
Aktarılmayacak Veriler: Öğrenci ad-soyadı, öğrenci numarası ve ödünç geçmişi dahil edilmez.
Onay: [Paylaşımı Onayla]  [İptal]

Paylaşım bağlantısı veya modal penceresi yalnızca kullanıcının açık onayıyla oluşturulur ve harici herhangi bir paylaşım tetiklenmez; açık onay olmadan paylaşım yapılmaz (`US-21.3`).

## P 03 Kapsam dışı / harici hesap kuralı

KAPSAM KISITLAMASI             Sistem Kuralı
Harici Sosyal Medya Hesabı Bağlama: Yok / Kapsam Dışı
Kişisel Ortam Açma / Kişisel Veri Aktarımı: Yapılmaz

Öğrenci ad-soyadı, öğrenci numarası ve ödünç geçmişi gibi bilgiler paylaşıma aktarılmaz; harici sosyal medya hesabı bağlama veya bağlantısı bulunmaz (`US-21.2`).

## İşlem sırası

Kitap detay ekranında "Paylaş" seçildiğinde -> Yalnızca açık kitap adı ve yazar bilgisiyle paylaşım kapsamını aç
  -> Kullanıcı açık onay verirse -> Kapsamda ("Kitap Adı" + "Yazar") paylaşım içeriği oluştur; öğrenci ad-soyadı, numara veya ödünç geçmişi ekleme ve harici paylaşım tetikleme
  -> Kullanıcı onay vermezse -> Paylaşım içeriği oluşturma
  -> Harici sosyal medya hesabı bağlama veya kişisel veri aktarımı -> Kapsam dışında tut ve yapma

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Paylaşım içeriğinde yalnızca seçilen açık kitap adı ve yazar bilgisi paylaşım kapsamına dahil olmalıdır | P 01 ve İşlem sırası | US-21.1 |
| 2. Paylaşım işlemi kullanıcı onayı açık onay olmadan gerçekleşmemelidir | P 02 ve İşlem sırası | US-21.3 |
| 3. Harici sosyal medya hesabı bağlama, kişisel ortam açma ve kişisel veri aktarımı yapılmamalıdır | P 01, P 03 ve İşlem sırası | US-21.2 |

