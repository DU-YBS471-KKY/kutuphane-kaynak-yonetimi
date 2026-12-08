# Sprint 4 Planning ve kapsam kaydı

Mert Seçkin — 7 Aralık 2026. Sprint 4 ara kaydı; sprint kapanış raporu değildir.

| Sprint | Sprint 4 |
| :---- | :---- |
| **PO** | Kübra Şen |
| **SM** | Mert Seçkin |
| **Hazırlayan / takip** | Planning sorumlusu Kübra; açılış hazırlığı Mert |
| **Eski plan** | Önceki plan: 25 Kasım – 2 Aralık 2026. Gerçek açılış güncel planda kayıtlıdır. |
| **Güncel tarih planı** | 27 Kasım 2026 23.09 – 11 Aralık 2026 23.55 (Türkiye saati). Jira’da Sprint 4 aktif. |
| **Kayıt tarihi** | 27 Kasım 2026 |

Sprint 4’ü 27 Kasım 23.09’da 8 iş / 16 Story puanıyla başlattım; bitiş 11 Aralık 23.55. PO Kübra, SM benim. 29 Kasım kontrolümde US-20’nin Enes tarafından yeniden sprinte alındığını gördüm: Jira’da 6 Story / 21 SP ve 3 bug olmak üzere 9 iş, Enes’te 15 SP var. Slack #all-codex’te 27 Kasım 22.17’de Eray devralmayacağını, 23.39’da Enes işi üstlenip sprinte eklediğini teyit etmiş. Devir yanıtı beklenmiyor. Kübra güncel kapsamı 1 Aralık’ta kabul etti; 6 Aralık ara kontrol kararı PR #71’de ve bu raporda kayıtlı. US-20 tarihlerini sprintle eşitledim; açılış kaydını korudum. KKY-30’u kopya olarak sprint dışında kapattım.

## **1.1 Sprint hedefi**

Ödünç sonrası bildirim, ceza ve tahsilat akışlarını hazırlamak; sınırlı kitap paylaşımını ve üç ders bug’ının çözüm akışlarını bağımsız kontrollerle doğrulamak.

## **1.2 Roller ve devir**

| Kişi | Sprint 4 rolü | Sorumluluk |
| :---- | :---- | :---- |
| Mert | Scrum Master | Sprint açılışı/kapanışı, Daily ve pano takibi, Jira grafik ve kanıtları; KKY-29. |
| Kübra | Product Owner | Sprint hedefi, öncelik ve kapsam kararı, Planning; kontrolü tamamlanan işlerin ürün kabulü; US-16/17. |
| Eray | Geliştirici | PO kararlarını Kübra’ya devretme; PR #62 bağımsız incelemesi ve açık ürün sorularına bilgi desteği. |
| Esat | Geliştirici | SM işleyişini Mert’e devretme; KKY-27; Enes’in PR #63 gereksinim incelemesi. |
| Kadir | Geliştirici | PR #64 ve #62 incelemesi; KKY-28; Review raporu ve bug/issue takibi. |
| Enes | Geliştirici | US-18/19/20/21 ekran/akış ve senaryoları; Trello, risk ve retrospektif takibi. |

Eray’ın Sprint 3 sırasında verdiği ürün kararları ve Esat’ın gerçekleşen açılış/kapanış kayıtları geçmiş sprintin kaydıdır. Sprint 4’ün yeni ürün kararlarını Kübra verir; Jira sprint yönetimini ben yürütürüm. Geliştirici, bu projede belge, ekran taslağı ve kontrol senaryosu hazırlayan kişidir.

## **1.3 Şimdi kim ne yapacak**

| Kişi | Şimdi yapacağı | Neyi veya kimi bekliyor |
| :---- | :---- | :---- |
| Mert | 7 Aralık’ta onaylı #73’ü develop’a birleştirdim. KKY-29’un beş kontrol sonucunu Kübra’nın 5 Aralık Jira kaydına atıfla test ve tasarım eklerine aktardım. Kontrol ve PO kabulü tamam olan KKY-28/29’u Jira’da Done yaptım; ortak rapor ve günlük kayıtlarımı güncelledim. | #61/#64/#65/#73 birleşti; KKY-28/29 için ürün kabulü beklenmiyor. Kapanış kayıtlarını içeren yeni PR bağımsız incelemeye sunulacak. 6 Aralık kapsam değerlendirmesinin sonucunu Kübra’dan bekliyorum; bu, diğer takip işlerimi durdurmuyor. |
| Kübra | #73’ü onayladı; KKY-28/29’un ürün kabulünü 5 Aralık’ta Jira’ya yazdı. US-16/17 için Kadir’in senaryo sonuçlarından sonra kabulü kaydeder. #63/#70’in güncel dosyalarını yeniden inceler; US-20’nin kapsamda kalması veya Product Backlog’a dönmesi için 6 Aralık ara değerlendirmesinin sonucunu kaydeder. | #62 için genel incelemeler tamam; 12 senaryonun gözlenen sonuçlarını Kadir’den bekliyor. #63/#70 için Enes’in kalan dosya ve kriter düzeltmelerini bekliyor. |
| Eray | #62 ve #69 incelemeleri tamam. 6 saat kapasitesini 29 Kasım’da teyit etti. Esat’la S1/S2 teslim ve erişim bilgisini netleştirir; eski boş patch-1 dalını Kadir’le değerlendirir. | US-20 için devir yanıtı beklenmiyor; sorumlu Enes. Eski dal için Kadir’le, teslim bilgisi için Esat’la eşleştirme yapılacak. |
| Esat | KKY-27 için fix/kky-27-baslik-arama dalında çözüm eki ve altı senaryo hazırladı; PR açıp bağımsız incelemeye sunar, Jira’daki To Do durumunu gerçek çalışmasıyla eşitler. US-18/19 ve #63’ü bağımsız kontrol eder; kapasitesini ve günlüğünü yazar. | KKY-27 hazırlığı için bekleyen kişi yok. #63’ün nihai kontrolü Enes’in düzeltmesinden sonra yapılır. |
| Kadir | #62/#64 incelemeleri, S3 retrospektif görüşü, dal temizliği ve KKY-28 hazırlığı tamam; KKY-28’in PO kabulü de geldi. US-16/17’nin 12 senaryosuna baktığı bölümü ve gözlenen sonucu kaydeder; Issue #55’te PO Kübra ve 2 SP bilgisini, kapasite ve günlük kaydını günceller. | KKY-28 için kontrol ve ürün kabulü tamam. US-16/17 senaryo sonuçlarını yazmak için kimseyi beklemiyor; bu sonuçları Kübra bekliyor. |
| Enes | 5–7 Aralık’ta gereksinim, tasarım ve kontrol dosyalarını güncelledi. 7 Aralık SM kontrolümde #70’te US-18/19/20 dosyaları da kaldığı, #63/#68/#70 sürümlerinin farklı olduğu ve kriter/senaryo eşleştirmelerinin tamamlanmadığı görüldü. US-18/19’u Done yapmış; bağımsız kontrol ve PO kabulü henüz kayıtlı değil. Bu bulguları düzeltip kontrol eden üyeye yeniden sunar.  | #63 ve US-18/19 için Esat'ın bağımsız kontrolünü; #63/#70 ve tasarım/kontrol dosyaları ile ürün kabulleri için Kübra'nın inceleme/kabulünü bekliyor  |

## **1.4 29 Kasım ara kaydı**

| İş | Sorumlu | SP | 29 Kasım durumu | Çıktı ve kontrol |
| :---- | :---- | :---- | :---- | :---- |
| KKY-23 / US-16 | Kübra | 3 | To Do; PR #62 hazır | İade hatırlatması ve 6 kontrol senaryosu. İnceleme: Eray/Kadir. |
| KKY-24 / US-17 | Kübra | 3 | To Do; PR #62 hazır | Rezervasyon bildirimi ve 6 senaryo. İnceleme: Eray/Kadir. |
| KKY-16 / US-18 | Enes | 5 | Taslaklar PR #63 ve #67–70’te; kontrol bekliyor | Ceza hesabı ekran/akışı ve sınır senaryoları. |
| KKY-17 / US-19 | Enes | 3 | Taslaklar PR #63 ve #67–70’te; kontrol bekliyor | Tahsilat ve makbuz ekran/akışı; US-18’e dayanır. |
| KKY-18 / US-20 (sorumlu Enes) | Enes | 5 | Taslaklar PR #63 ve #67–70’te; kontrol bekliyor | 27 Kasım Slack teyidiyle Enes’te 5 SP ve Jira sprintinde. Taslak PR #69 kabul kriterlerine göre düzeltilecek; PO kapsam/iş yükü kaydı ayrıca netleştirilecek. |
| KKY-26 / US-21 | Enes | 2 | Taslaklar PR #63 ve #67–70’te; kontrol bekliyor | Kullanıcı onayıyla kitap adı/yazar paylaşımı; QA Kübra. |
| KKY-27 | Esat | - | To Do | Kitap adıyla arama ders bug’ı; adım ve kontrol sonucu. |
| KKY-28 | Kadir | - | To Do | 3 kitap limiti ders bug’ı; sınır ve ret kontrolü. |
| KKY-29 | Mert | - | In Progress; PR #61 | İade sonrası aktif/geçmiş liste akışı; 5 senaryo, QA bekliyor. |

Yukarıdaki tablo 29 Kasım ara kaydıdır. 5 Aralık kontrolünde kapsam 9 iş / 21 SP: 7 iş In Progress, 2 iş To Do (KKY-27 ve KKY-26), Done iş yok. US-20 Enes’te; Kübra kapsamı ve 6 Aralık ara kontrolünü kaydetti. Açılıştaki 8 iş / 16 SP geçmiş kayıt olarak korunur. Güncel çıktı ve inceleme sonuçları 3.1’de izlenir; PR birleşmesi tek başına ürün kabulü değildir.

## **1.5 Kapasite ve açılış teyidi**

| Üye | Ayırabileceği toplam saat | Teyit |
| :---- | :---- | :---- |
| Mert | 6 saat (planlama tahmini) | 29 Kasım: kalan iş yükü tahmini; gerçekleşen süre değil. |
| Kübra | 8 saat | Teyit ettim (27 Kasım). |
| Eray | 6 saat | Teyit ettim (29 Kasım). |
| Esat |  | Üye teyidi bekleniyor |
| Kadir | 6 saat | 8 Aralık'ta teyit ettim. KKY-28 ve inceleme işleri dahil. |
| Enes | 12 saat | Teyit ettim (28 Kasım). |

Öncelik: KKY-29 → 23 → 24 → 16 → 27/28 → 17 → 26; US-20 en düşük öncelikte ve Enes’te; sorumluluk ve PO kapsam teyidi tamam. 6 Aralık kararı aşağıda kayıtlı. Planlama için kendi kalan iş yükümü 6 saat, bunun içinde KKY-29 bulgu düzeltmesi/yeniden kontrolünü 1 saat olarak tahmin ettim; bunlar gerçekleşen çalışma süresi değildir. Enes 28 Kasım’da 12 saat bildirdi. Kübra 8 saat teyidi girdi; aynı satırın 11 Aralık planını kapsayıp kapsamadığı netleştirilecek. Eray 29 Kasım’da 6 saatini teyit etti; Esat ve Kadir güncel kapasite ve bug eforlarını yazacak.

PO kapsam/iş yükü değerlendirmesi (Kübra, 1 Aralık): Güncel kapsamı 6 Story / 21 SP + 3 bug = 9 iş olarak kabul ediyorum; açılış kaydı (8 iş / 16 SP) ayrı korunur. Enes'teki 15 SP (yaklaşık %71), 12 saatlik kapasitesine göre risklidir. Öncelik sırası US-18 → US-19 → US-21 → US-20. 6 Aralık'ta US-18/19 bulguları hâlâ açıksa US-20'yi Product Backlog'a geri alırım. Ürün kabulünü bağımsız kontrol tamamlandıktan sonra veririm. Ayrıntı: PR #71.

## **1.6 Tamamlanma kriterleri**

1. Çıktı kabul kriterlerini ve kaydedilen PO kararlarını karşılar.  
2. Başka bir üye inceler; bulgular düzeltilir ve kontrol sonucu yazılır.  
3. PR onaylanıp birleşir; Jira’da çıktı, kontrol ve kabul bağlantısı yer alır.
