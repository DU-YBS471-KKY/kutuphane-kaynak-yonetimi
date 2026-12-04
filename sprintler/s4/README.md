# Sprint 4 güncel çalışma ve görev sırası

Mert Seçkin — 5 Aralık 2026. Sprint 4 ara kaydı; kapanış raporu değildir.

Sprint 4, 27 Kasım 23.09–11 Aralık 23.55 (Türkiye) aralığında aktif. PO Kübra, SM benim. Açılış 8 iş / 16 SP; US-20 eklendikten sonra kapsam 6 Story / 21 SP + 3 bug = 9 iş. US-20 Enes’te. Kübra kapsamı 1 Aralık’ta kabul etti; Enes’in 15 SP yükü için 6 Aralık ara kontrolü belirledi.

5 Aralık’ta #71 ve #72’yi inceleyip onayladım. Onaylı #61, #62, #64, #65, #66, #71 ve #72’yi develop’a birleştirdim; kaynak dalları otomatik silindi. Jira ve Trello takip metinlerini güncelledim. Jira’da 7 iş In Progress, KKY-27 ve KKY-26 To Do, Done iş yok. Bağımsız inceleme ile PO’nun son ürün kabulü ayrı kaydedilir.

| Kişi | Şimdi yapacağı | Neyi veya kimi bekliyor |
| :---- | :---- | :---- |
| Mert | 5 Aralık’ta #71 ve #72’yi inceledim ve onayladım; #61, #62, #64, #65, #66, #71 ve #72’yi develop’a birleştirdim. Rapor, günlük, Jira ve Trello kayıtlarını eşitledim; 6 Aralık ara kontrolünü ve ürün kabullerini takip ediyorum. | #61/#64/#65 için onay beklenmiyor; birleştiler. KKY-28/29’un Jira’daki son ürün kabulü Kübra’da. Güncel rapor dosyalarım ayrıca bağımsız incelemeye sunulacak. |
| Kübra | #61/#65/#66 onayları ve #71 PO değerlendirmesi tamam; dosyalar birleşti. US-16/17 ve KKY-28/29’un ürün kabullerini kaydeder. #63/#70 düzeltmelerini yeniden inceler; 6 Aralık’ta US-18/19 bulguları açıksa US-20’yi Product Backlog’a alır. | #62 için Eray ve Kadir’in incelemeleri tamam. #63/#70’in yeniden kontrolü için Enes’in düzeltmeleri bekleniyor. |
| Eray | #62 ve #69 incelemeleri tamam. 6 saat kapasitesini 29 Kasım’da teyit etti. Esat’la S1/S2 teslim ve erişim bilgisini netleştirir; eski boş patch-1 dalını Kadir’le değerlendirir. | US-20 için devir yanıtı beklenmiyor; sorumlu Enes. Eski dal için Kadir’le, teslim bilgisi için Esat’la eşleştirme yapılacak. |
| Esat | KKY-27 arama bug’ının çözüm/senaryosunu ve eforunu hazırlar. US-18/19 dosyalarının bağımsız kontrolünü ve #63 incelemesini tamamlar; kapasitesini ve kendi günlüğünü yazar. | KKY-27 hazırlığı için bekleyen kişi yok. #63’ün nihai kontrolü Enes’in düzeltmesinden sonra yapılır. |
| Kadir | #62/#64 incelemeleri, S3 retrospektif görüşü ve dal temizliği tamam. #72’nin dört senaryosunu Mert uyumlu buldu; dosya birleşti. Kübra’nın ürün kabulünü takip eder; Issue #55’in eski PO/puan metnini, kapasite ve günlük kaydını günceller. | #72 için Mert’in kontrolü tamam; son ürün kabulü Kübra’da. Diğer kayıt işlerine başlayabilir. |
| Enes | #63 ve #70’te Jira anahtarı/adresi, US-18 puanı, senaryo numaraları ve kontrol bağlantılarını düzeltir; #70’te yalnız US-21 kalmasını sağlar. #66 ve #69 birleşti. US-21 günlük/pano farkını giderir; eski PDF dalını Kadir’le değerlendirir. | Düzeltmelere başlamak için bekleyen kişi yok. Sonrasında #63 ve US-18/19 için Esat’ın, #63/#70 ve ürün kabulü için Kübra’nın kontrolü beklenir. |

## Şimdi izlenecek sıra

1. Enes #63 ve #70’teki bulguları düzeltir. KKY-16 / US-18 5 SP, KKY-18 / US-20 5 SP olmalı; Jira adresi dagdelen41.atlassian.net. Senaryo numaraları ve test bağlantıları eşleşmeli. #70 yalnız US-21 değişikliğini içermeli.
2. Esat US-18/19’u bağımsız kontrol eder; #63 incelemesini ve kendi KKY-27 çözüm/senaryosunu tamamlar. #68’deki örtüşen değişikliklerin ayrıca birleştirilmesi gerekip gerekmediği bu kontrolle netleşir.
3. Kübra, düzeltmeleri yeniden inceler; US-16/17 ve KKY-28/29’un son ürün kabulünü kaydeder. #62 için Eray ve Kadir’in, #61 için Kübra’nın, #72 için benim incelemem tamam.
4. 6 Aralık’ta US-18/19 bulguları hâlâ açıksa Kübra’nın kaydettiği karara göre US-20 Product Backlog’a döner. Bu karar 5 Aralık’ta uygulanmış sayılmadı. US-20 taslağının #69 ile birleşmiş olması kapsam kararının yerine geçmez.
5. Gerçek kapanışta Review, Retro, Jira grafikleri ve kanıtlar tamamlanır; develop → main aktarımı ve sürüm etiketi Kadir’le kontrol edilerek hazırlanır.

## Dal takibi

Kadir’in 42 birleşmiş dalı temizlemesinden sonra onaylı yedi PR’ı birleştirdim; kaynak dalları otomatik silindi. Kontrolde 7 dal kaldı: main, develop, üç açık PR dalı (#63/#68/#70) ve iki eski dal. Bu rapor güncellemesi tek docs/sprint-4-rapor dalında incelenir. Günlük başına dal açılmaz. Enesulutas16-patch-1 ve ErayYakupDagdelen-patch-1 için karar sahipleri ve Kadir’de; bu dalları silmedim. Açık işlerin birleşmesi ve eski dalların değerlendirilmesiyle 4–5 etkin dal hedefine yaklaşılacak.

## Dosyalar

- [Planning ve kapsam kaydı](planning.md)
- [Daily kayıtları](daily.md)
- [Review, risk ve kriz takibi](review.md)
- [5 Aralık kontrol ve işlem kaydım](mert-5-aralik-kontrol.md)
- [Ortak raporun Word kopyası](Sprint_4_Raporu.docx)
- [KKY-28 senaryo bazında bağımsız kontrol sonucu](../../test/kky-28-uc-kitap-siniri-kontrol.md)

## Doğruladığım kayıtlar

[KKY-28 incelemem](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/72#pullrequestreview-6197110435), [PO kaydı incelemem](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/71#pullrequestreview-6197118281), [bildirim taslakları](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/62), [KKY-29 akışım](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/61).
