# US 21 belge kontrol senaryoları

Hazırlayan: Enes Ulutaş | 05 Aralık 2026
Jira: KKY-26 | Sprint 4

Senaryoları kabul kriterleri ve paylaşım ekranı/tasarım kayıtları üzerinden hazırladım. Bu bir belge kontrolüdür; gerçek paylaşım veya harici hesap bağlantısı yoktur. Sonuç sütunu bağımsız kontrolden sonra işlenecektir.

Örnek veriler gerçek kayıt değildir. Bugünün tarihi 05.12.2026. 200000001 ("Örnek Öğrenci"): kitap detay ekranında "Örnek Kitap A" (Yazar: "Örnek Yazar A") açılır; Paylaş aksiyonu tetiklenir ve kullanıcı onayı ile paylaşılan alanların kapsamı kontrol edilir. Harici sosyal medya hesabı bağlama akışı senaryoda ayrıca değerlendirilir.

| Kod | Kriter | Kontrol girdisi ve adım | Beklenen sonuç | Belgedeki kanıt | Sonuç |
| :--- | :--- | :--- | :--- | :--- | :--- |
| KS-21-01 | 1 | 200000001 numaralı kullanıcı kitap detay ekranında Paylaş seçeneğine tıklar ve açık onay ekranında paylaşımı onaylar. | Açık onay alındıktan sonra paylaşım işlemi ilerler; onay verilmezse paylaşım yapılmaz. | Tasarım ve paylaşım akışı | Devam Ediyor  |
| KS-21-02 | 2 | Onaylanan paylaşım içeriğinde hangi alanların yer aldığı kontrol edilir. | Yalnızca kitap adı ve yazar bilgisi paylaşılır; öğrenci bilgisi veya ödünç geçmişi aktarılmaz. | Tasarım ve veri kapsamı | Devam Ediyor  |
| KS-21-03 | 3 | Uygulamada harici sosyal medya hesabı bağlama ekranı veya bağlantısı olup olmadığı kontrol edilir. | Harici sosyal medya hesabı bağlama ekranı bulunmaz. | Tasarım ve kapsam notu | Devam Ediyor 

Kontrol için `tasarim/` ve `docs/` altındaki US-21 paylaşım ekranı kayıtlarına bakılmalı.
