# Sprint 4 güncel çalışma ve görev sırası

Mert Seçkin — 7 Aralık 2026. Sprint 4 ara kaydı; sprint kapanış raporu değildir.

Sprint 4, 27 Kasım 23.09–11 Aralık 23.55 (Türkiye) aralığında aktif. PO Kübra, SM benim. Açılış 8 iş / 16 SP; US-20 eklendikten sonra kapsam 6 Story / 21 SP + 3 bug = 9 iş. US-20 Enes’te.

Kübra’nın onayladığı #73’ü 7 Aralık’ta develop’a birleştirdim. KKY-28 ve KKY-29’un 5 Aralık bağımsız kontrol/PO kabullerini doğruladım; iki bug’ı Jira’da Done yaptım. KKY-29’un beş gözlemini Kübra’ya atıfla test ve tasarım eklerine aktardım. Bu PR yeni ürün davranışı eklemiyor; mevcut kontrol ve kabul kayıtlarını dosyalarla eşitliyor.

Jira’da 4 Done, 4 In Progress, 1 To Do var. Done görünen US-18/19’da bağımsız kontrol, PO kabulü ve açık PR’ların kapanış kanıtı eksik; bunları kabul edilmiş teslim olarak saymadım. KKY-27 için Esat’ın dalında çözüm eki ve altı senaryo hazır, henüz PR yok.

| Kişi | Şimdi yapacağı | Neyi veya kimi bekliyor |
| :---- | :---- | :---- |
| Mert | 7 Aralık’ta onaylı #73’ü develop’a birleştirdim. KKY-29’un beş kontrol sonucunu Kübra’nın 5 Aralık Jira kaydına atıfla test ve tasarım eklerine aktardım. Kontrol ve PO kabulü tamam olan KKY-28/29’u Jira’da Done yaptım; ortak rapor ve günlük kayıtlarımı güncelledim. | #61/#64/#65/#73 birleşti; KKY-28/29 için ürün kabulü beklenmiyor. Kapanış kayıtlarını içeren yeni PR bağımsız incelemeye sunulacak. 6 Aralık kapsam değerlendirmesinin sonucunu Kübra’dan bekliyorum; bu, diğer takip işlerimi durdurmuyor. |
| Kübra | #73’ü onayladı; KKY-28/29’un ürün kabulünü 5 Aralık’ta Jira’ya yazdı. US-16/17 için Kadir’in senaryo sonuçlarından sonra kabulü kaydeder. #63/#70’in güncel dosyalarını yeniden inceler; US-20’nin kapsamda kalması veya Product Backlog’a dönmesi için 6 Aralık ara değerlendirmesinin sonucunu kaydeder. | #62 için genel incelemeler tamam; 12 senaryonun gözlenen sonuçlarını Kadir’den bekliyor. #63/#70 için Enes’in kalan dosya ve kriter düzeltmelerini bekliyor. |
| Eray | #62 ve #69 incelemeleri tamam. 6 saat kapasitesini 29 Kasım’da teyit etti. Esat’la S1/S2 teslim ve erişim bilgisini netleştirir; eski boş patch-1 dalını Kadir’le değerlendirir. | US-20 için devir yanıtı beklenmiyor; sorumlu Enes. Eski dal için Kadir’le, teslim bilgisi için Esat’la eşleştirme yapılacak. |
| Esat | KKY-27 için fix/kky-27-baslik-arama dalında çözüm eki ve altı senaryo hazırladı; PR açıp bağımsız incelemeye sunar, Jira’daki To Do durumunu gerçek çalışmasıyla eşitler. US-18/19 ve #63’ü bağımsız kontrol eder; kapasitesini ve günlüğünü yazar. | KKY-27 hazırlığı için bekleyen kişi yok. #63’ün nihai kontrolü Enes’in düzeltmesinden sonra yapılır. |
| Kadir | #62/#64 incelemeleri, S3 retrospektif görüşü, dal temizliği ve KKY-28 hazırlığı tamam; KKY-28’in PO kabulü de geldi. US-16/17’nin 12 senaryosuna baktığı bölümü ve gözlenen sonucu kaydeder; Issue #55’te PO Kübra ve 2 SP bilgisini, kapasite ve günlük kaydını günceller. | KKY-28 için kontrol ve ürün kabulü tamam. US-16/17 senaryo sonuçlarını yazmak için kimseyi beklemiyor; bu sonuçları Kübra bekliyor. |
| Enes | 5–7 Aralık’ta gereksinim, tasarım ve kontrol dosyalarını güncelledi. 7 Aralık SM kontrolümde #70’te US-18/19/20 dosyaları da kaldığı, #63/#68/#70 sürümlerinin farklı olduğu ve kriter/senaryo eşleştirmelerinin tamamlanmadığı görüldü. US-18/19’u Done yapmış; bağımsız kontrol ve PO kabulü henüz kayıtlı değil. Bu bulguları düzeltip kontrol eden üyeye yeniden sunar.  | #63 ve US-18/19 için Esat'ın bağımsız kontrolünü; #63/#70 ve tasarım/kontrol dosyaları ile ürün kabulleri için Kübra'nın inceleme/kabulünü bekliyor  |

## Sonraki sıra

1. Enes #63/#68/#70’in farklı sürümlerini, kriter/senaryo anlamlarını ve bağlantılarını eşitler. #70’te US-18/19/20 dosyaları da var; yalnız US-21 kapsamına indirilmiş olduğu henüz doğrulanmadı. US-18’de sıfır tutar/dolaylı kayıt kuralları Jira’daki kriterlerle eşitlenmeli. Kaynağı olmayan cite etiketleri ve belge dışı yönlendirmeler temizlenmeli.
2. Esat US-18/19 ve #63 için bağımsız kontrolü tamamlar; kontrol eden kişi, baktığı bölüm ve gözlenen sonuç yazılır. Enes’in kendi hazırladığı senaryoya Tamamlandı yazması bağımsız kontrol yerine geçmez.
3. Kadir US-16/17’nin toplam 12 senaryosunu değerlendirip sonuçlarını kaydeder; Kübra sonra ürün kabulünü verir. Genel PR onayı ile senaryo bazında gözlem kaydı ayrı izlenir.
4. Kübra, 6 Aralık ara değerlendirmesinin sonucunu kaydeder: US-20 kapsamda mı kalıyor, Product Backlog’a mı dönüyor? 1 Aralık koşullu kararını onun adına gerçekleşmiş saymadım; US-20 hâlâ sprintte.
5. Sprint sonunda Review/Retro ve Jira kapanış grafikleri tamamlanır; develop → main aktarımı ve sürüm etiketi Kadir’le kontrol edilerek hazırlanır.

## Dal ve PR takibi

#73 birleşti ve eski rapor dalı otomatik silindi. Bugünkü sonuç/rapor aktarımını yeniden aynı docs/sprint-4-rapor dalından incelemeye sunuyorum; günlük başına ayrı dal açmadım. Enes’in #63/#68/#70 PR’ları açık. Esat’ın fix/kky-27-baslik-arama dalı ve sahiplerine sorulacak iki eski patch-1 dalı ayrıca duruyor. Eski iki dalı silmedim.

## Dosyalar

- [Planning ve kapsam kaydı](planning.md)
- [Daily kayıtları](daily.md)
- [Review, risk ve kriz takibi](review.md)
- [7 Aralık işlem ve kapanış kaydım](mert-7-aralik-kapanis.md)
- [Ortak raporun Word kopyası](Sprint_4_Raporu.docx)
- [KKY-29 kontrol sonuçları](../../test/kky-29-iade-liste-kontrol.md)

[Onaylı rapor #73](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/73), [KKY-29 kabul kaydı](https://dagdelen41.atlassian.net/browse/KKY-29), [KKY-28 kabul kaydı](https://dagdelen41.atlassian.net/browse/KKY-28).
