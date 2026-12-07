# US 21 kitap detayından güvenli paylaşım ekranı ve işlem akışı

**Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 07 Aralık 2026
**Jira:** KKY-26 | **Sprint 4** | **2 SP**
**Durum:** Belge kontrolü ve inceleme için hazırlandı.

Öğrencinin (Üye) kitap detay ekranında yalnızca seçilen açık kitap adı ve yazar bilgisini içeren sınırlı kapsamda paylaşım yapması, paylaşım bağlantısı veya penceresinin yalnızca kullanıcının açık onayıyla oluşturulması ve harici sosyal medya hesabı bağlama, kişisel ortam açma ile kişisel veri (öğrenci ad-soyadı, öğrenci numarası, ödünç geçmişi) aktarımının yapılmaması bu akışta gösterilir. Ekranlar taslak niteliğindedir; gerçek paylaşım veya harici hesap bağlantısı yoktur.

## P 01 Kitap detay ekranı ve paylaşım aksiyonu

KİTAP DETAY EKRANI               Rol: Öğrenci (Üye)
Kitap Adı: Örnek Kitap A         Yazar: Örnek Yazar A
Durum Bilgisi: Raflarda / Açık Kitap Bilgisi
Aksiyon: [Paylaş]

Paylaşım aksiyonu yalnızca açık "Kitap Adı" ve "Yazar" bilgisiyle sınırlandırılır; harici sosyal medya hesabı bağlama ve kişisel ortam açma özellikleri kapsam dışıdır ve ekranda yer almaz.

## P 02 Açık onay penceresi ve paylaşım kapsamı

GÜVENLİ PAYLAŞIM ONAYI            Rol: Öğrenci (Üye)
Paylaşılacak İçerik Kapsamı:
- Kitap Adı: Örnek Kitap A
- Yazar: Örnek Yazar A
Aktarılmayacak Veriler: Öğrenci ad-soyadı, öğrenci numarası ve ödünç geçmişi dahil edilmez.
Onay: [Paylaşımı Onayla]  [İptal]

Paylaşım bağlantısı veya modal penceresi yalnızca kullanıcının açık onayıyla oluşturulur ve harici herhangi bir paylaşım tetiklenmez; açık onay verilmezse paylaşım yapılmaz.

## P 03 Kapsam dışı / harici hesap kuralı

KAPSAM KONTROLÜ                  Sistem Kuralı
Harici Sosyal Medya Hesabı Bağlama: Yok / Kapsam Dışı
Kişisel Ortam Açma / Kişisel Veri Aktarımı: Yapılmaz

Öğrenci ad-soyadı, öğrenci numarası ve ödünç geçmişi gibi bilgiler paylaşıma aktarılmaz; harici sosyal medya hesabı bağlama ekranı veya bağlantısı bulunmaz.

## İşlem sırası

Kitap detay ekranında "Paylaş" seçildiğinde -> Yalnızca açık Kitap Adı ve Yazar bilgisiyle paylaşım onay ekranını aç
  -> Kullanıcı açık onay verirse -> Sınırlı kapsamlı (Kitap Adı + Yazar) paylaşım içeriğini oluştur; öğrenci bilgisi veya ödünç geçmişi ekleme ve harici paylaşım tetikleme
  -> Kullanıcı açık onay vermezse -> Paylaşım işlemini yapma
  -> Harici sosyal medya hesabı bağlama veya kişisel veri aktarımı -> Kapsam dışında tut ve sunma

| Kabul kriteri veya kapsam kuralı | Tasarım kanıtı | Kontrol kaydı |
| :--- | :--- | :--- |
| 1. Paylaşım içeriğinde yalnızca seçilen açık kitap adı ve yazar bilgisi yer alır; açık onay olmadan işlem gerçekleşmez | P 01, P 02 ve İşlem sırası | KS-21-01 |
| 2. Açık onay ile yalnızca kitap adı ve yazar paylaşılır; öğrenci ad-soyadı, numara ve ödünç geçmişi aktarılmaz | P 02, P 03 ve İşlem sırası | KS-21-02 |
| 3. Harici sosyal medya hesabı bağlama, kişisel ortam açma ve kişisel veri aktarımı yapılmaz | P 01, P 03 ve İşlem sırası | KS-21-03 |

[Kontrol senaryoları](../test/us-21-kontrol.md) · [Gereksinimler](../docs/gereksinimler)
```[cite: 10, 11]

Böylece **US-18, US-19, US-20 ve US-21** için `tasarim/` altındaki tasarım dosyalarının tamamını oluşturduk[cite: 10, 11]. İstersen dosyaları PR dalına ekleyip commit ettikten sonra son bir kontrol veya başka bir adım için buradayım.
