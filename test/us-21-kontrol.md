# US 21 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 09 Aralık 2026
Jira: KKY-26 | Sprint 4

Senaryolar; kabul kriterleri ve ekran/tasarım kayıtları üzerinden hazırlanır. Bu bir belge kontrolüdür; gerçek paylaşım veya harici hesap bağlantısı yoktur. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 09.12.2026. Öğrenci (Üye) rolüyle kitap detay ekranında ("Örnek Kitap A", Yazar: "Örnek Yazar A") için paylaşım kapsamı kontrol edilir; açık onay olmadan paylaşım yapılmadığı ve kişisel veri aktarımı ile harici hesap bağlama veya kişisel ortam açma işlemlerinin yapılmadığı doğrulanır.

| Kod | Kriter | Kontrol girdisi ve adımı | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| US-21.1 | 1 | Öğrenci (Üye) rolüyle kitap detay ekranında Paylaş aksiyonu ve paylaşım öncesi açık onay durumu kontrol edilir. | Kitap detay ekranında Paylaş aksiyonu bulunur ve paylaşım öncesinde kullanıcıdan açık onay alınır; onay verilmeden paylaşım yapılmaz. | Tasarım ve paylaşım akışı (`P 01`, `P 02`) | Bekliyor |
| US-21.2 | 2 | Kitap detay ekranında Paylaş sayfasında paylaşım içeriğine hangi alanların dahil olduğu ve kişisel veri aktarımı kontrol edilir. | Paylaşım içeriğinde yalnızca kitap adı ve yazar bilgisi yer alır; öğrenci bilgisi veya ödünç geçmişi aktarılmaz. | Tasarım ve paylaşım akışı (`P 02`) | Bekliyor |
| US-21.3 | 3 | Uygulamada harici hesap bağlama ekranı, harici sosyal medya hesabı bağlama veya kişisel ortam açma durumu kontrol edilir. | Harici hesap bağlama ekranı bulunmaz; akış bağımsız kontrol senaryosuyla doğrulanır. | Tasarım ve kapsam kuralı (`P 01`, `P 03`) | Bekliyor |
