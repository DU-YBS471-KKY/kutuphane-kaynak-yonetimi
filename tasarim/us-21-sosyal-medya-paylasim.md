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
AA-21.2 Kullanıcı Onayı ve Paylaşım İsteği Oluşturma
PAYLAŞIM ONAY ADIMI         Durum: Kullanıcı
[ ] Kitap adı ve yazar bilgisinin paylaşılmasını onaylıyorum.
[ ] Sosyal medya hesabı bağlanmayacağını ve kişisel veri aktarılmayacağını anladım.
İşlem: [Paylaşım Metni Oluştur]
Kullanıcı onayı vermeden paylaşım taslağı tamamlanmaz; onay verildiğinde paylaşım taslağı hazırlanır.
AA-21.3 Kapsam Dışı Güvenlik Kuralları (Sosyal Medya Hesabı, Kişisel Ortam, Kişisel Veri)Sosyal medya hesabı bağlama akışı veya bağlantısı sunulmaz.Kişisel çalışma/paylaşım ortamı açılmaz.Öğrenci/kullanıcı kimlik, iletişim, hesap veya ödünç geçmişi verileri paylaşım paketine dahil edilmez.AA-21.4 İşlem SırasıKitap detayında "Paylaş" seçildiğinde -> Yalnızca kitap adı ve yazar bilgilerini önizlemeye getir-> Kullanıcı onayı işaretli mi?-> Hayır: Paylaşımı başlatma, onay gerekliliğini belirt-> Evet: Paylaşım metni/bağlantısını oluştur ve sonucu göster (sosyal medya hesabı bağlama ve kişisel veri aktarımı olmadan)Kabul Kriteri veya Kapsam KuralıDavranış KanıtıKontrol Kaydı1. Yalnızca kitap adı ve yazar paylaşılırAA-21.1 ve AA-21.2 ekranlarıKS-21.12. Açık onay olmadan paylaşım olmazAA-21.2 ve AA-21.4 uyarısıKS-21.23. Sosyal medya hesabı bağlama, kişisel ortam açma ve kişisel veri aktarımı yapılmazAA-21.3 ve AA-21.4 kapsam kuralıKS-21.3AA-21.5 PO KurallarıSprint 4 kapsam ve gereksinim dokümanlarına göre aşağıdaki kurallar esas alınır:Enes'in Sprint 4'te verdiği yanıtla paylaşım kapsamı geçerlidir: yalnızca kitap adı ve yazar paylaşılır; sosyal medya hesabı bağlama, kişisel ortam açma ve kişisel veri aktarımı yapılmaz.Tüm kullanıcı onayıyla ilerleyen bu akış, inceleme ve kabul kriterleriyle uyumludur.
