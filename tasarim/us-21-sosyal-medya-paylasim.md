# US-21: Sınırlı Kitap Bilgi Paylaşım Ekranı ve İşlem Akışı

- **Sorumlu:** Enes Ulutaş | **Tarih:** 28 Kasım 2026 | **Güncelleme:** 05 Aralık 2026
- **Jira:** `KKY-26` | **Üst Öğe / Epic:** `KKY-14 Ceza ve Rapor` | **Sprint:** `KKY Sprint 4` | **Story Points:** `2 SP`
- **Durum:** Sprint 4 kapsamında hazırlandı; inceleme ve ürün onayı bekliyor.

Kullanıcının kitap detayından yalnızca **"Kitap Adı"** ve **"Yazar"** bilgisini, açık kullanıcı onayıyla paylaşım metni/bağlantısı olarak hazırlamasını gösterir. Harici sosyal medya API çağrısı veya canlı paylaşım yapılmaz; sosyal medya hesabı bağlama, kişisel ortam açma ve kişisel veri aktarımı kapsam dışıdır.

## AA-21.1 Paylaşım Önizleme ve Sınırlı Veri Alanı

```text
KİTAP PAYLAŞIM TASLAĞI       Durum: Kullanıcı Onayı Bekleniyor
Paylaşılacak Alanlar (Sınırlı):
- Kitap Adı: Örnek Kitap A
- Yazar: Halide Edip Adıvar
Hariç Tutulan Bilgiler: Kullanıcı e-postası/telefonu, ödünç geçmişi, ceza/bakiye bilgisi,
sosyal medya hesabı bağlantısı ve kişisel ortam verisi paylaşılmaz.
