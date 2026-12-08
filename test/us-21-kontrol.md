# US 21 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 08 Aralık 2026
Jira: KKY-26 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek paylaşım veya harici hesap bağlantısı yoktur. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 08.12.2026. Öğrenci (Üye) rolüyle kitap detay ekranında "Örnek Kitap A" (Yazarı: "Örnek Yazar A") için paylaşım kapsamı kontrol edilir; açık onay olmadan paylaşım yapılmadığı ve kişisel veri aktarımı ile harici sosyal medya hesabı bağlama veya kişisel ortam açma işlemlerinin yapılmadığı doğrulanır.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-21.1 | 1 | Öğrenci (Üye) rolüyle kitap detay ekranında Paylaş seçilerek paylaşım içeriğine hangi alanların dahil olduğu kontrol edilir. | Paylaşım içeriğinde yalnızca seçilen açık kitap adı ve yazar bilgisi paylaşım kapsamına dahil olur. | Tasarım ve paylaşım akışı (`P 01`) | Tamamlandı |
| US-21.3 | 2 | Açık onay verilmeden veya iptal durumunda paylaşım bağlantısı/penceresi oluşturma davranışı kontrol edilir. | Paylaşım işlemi kullanıcının açık onayı olmadan gerçekleşmez; açık onay verilmeden paylaşım yapılmaz. | Tasarım ve paylaşım akışı (`P 02`) | Tamamlandı |
| US-21.2 | 3 | Uygulamada harici sosyal medya hesabı bağlama, kişisel ortam açma veya kişisel veri (ad-soyad, numara, ödünç geçmişi) aktarımı olup olmadığı kontrol edilir. | Harici sosyal medya hesabı bağlama, kişisel ortam açma ve kişisel veri aktarımı yapılmaz. | Tasarım ve kapsam kuralı (`P 01`, `P 03`) | Tamamlandı |

Kontrol için `tasarim/` ve `docs/` altındaki US-21 güvenli paylaşım kayıtlarına bakılmalıdır.
