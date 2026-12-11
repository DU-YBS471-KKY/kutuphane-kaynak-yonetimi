Mert Seçkin — 11 Aralık 2026. Sprint 4 ara kaydı; gerçek kapanış henüz yapılmadı.

# 1 SPRINT PLANNING NOTU

| Sprint | Sprint 4 |
| --- | --- |
| PO | Kübra Şen |
| SM | Mert Seçkin |
| Hazırlayan / takip | Planning sorumlusu Kübra; açılış hazırlığı Mert |
| Eski plan | Önceki plan: 25 Kasım – 2 Aralık 2026. Gerçek açılış güncel planda kayıtlıdır. |
| Güncel tarih planı | 27 Kasım 2026 23.09 – 11 Aralık 2026 23.55 (Türkiye saati). Jira’da Sprint 4 aktif. |
| Kayıt tarihi | 27 Kasım 2026 |

Sprint 4’ü 27 Kasım 23.09’da 8 iş / 16 SP ile başlattım; bitiş 11 Aralık 23.55. US-20’nin 27 Kasım 23.39’da Enes tarafından eklenmesiyle kapsam 9 iş / 21 SP olmuştu. Kübra’nın 8 Aralık’ta kaydettiği 6 Aralık ara değerlendirmesini uygulayıp US-20’yi Product Backlog’a aldım. Güncel kapsam 5 Story / 16 SP + 3 bug = 8 iş; Enes’in sprintteki yükü 10 SP. Önceki açılış ve ara kapsam kayıtları korunur. US-20’nin sorumlusu Enes; taslak ve Eray’ın incelemesi korunur, yeni takvim yeniden planlanacak. KKY-30 sprint dışında kapalı kopyadır.

## 1.1 Sprint hedefi

Ödünç sonrası bildirim, ceza ve tahsilat akışlarını hazırlamak; sınırlı kitap paylaşımını ve üç ders bug’ının çözüm akışlarını bağımsız kontrollerle doğrulamak.

## 1.2 Roller ve devir

| Kişi | Sprint 4 rolü | Sorumluluk |
| --- | --- | --- |
| Mert | Scrum Master | Sprint açılışı/kapanışı, Daily ve pano takibi, Jira grafik ve kanıtları; KKY-29. |
| Kübra | Product Owner | Sprint hedefi, öncelik ve kapsam kararı, Planning; kontrolü tamamlanan işlerin ürün kabulü; US-16/17. |
| Eray | Geliştirici | PO kararlarını Kübra’ya devretme; PR #62 bağımsız incelemesi ve açık ürün sorularına bilgi desteği. |
| Esat | Geliştirici | SM işleyişini Mert’e devretme; KKY-27; Enes’in PR #63 gereksinim incelemesi. |
| Kadir | Geliştirici | PR #64 ve #62 incelemesi; KKY-28; Review raporu ve bug/issue takibi. |
| Enes | Geliştirici | US-18/19/21 ekran/akış ve senaryoları; Trello, risk ve retrospektif takibi. US-20 Product Backlog’da Enes’te kalır. |

Eray’ın Sprint 3 sırasında verdiği ürün kararları ve Esat’ın gerçekleşen açılış/kapanış kayıtları geçmiş sprintin kaydıdır. Sprint 4’ün yeni ürün kararlarını Kübra verir; Jira sprint yönetimini ben yürütürüm. Geliştirici, bu projede belge, ekran taslağı ve kontrol senaryosu hazırlayan kişidir.

## 1.3 Şimdi kim ne yapacak

| Kişi | Şimdi yapacağı | Neyi veya kimi bekliyor |
| --- | --- | --- |
| Mert | 11 Aralık’ta #79’u inceleyip onayladım ve rapor dalıma birleştirdim. Kadir’in günlüklerini aktardım. Esat’ın US-18/19 için 7/7 kontrol sonucunu, kendi Daily ve retro kaydımı ve Kriz Simülasyonu #2 değerlendirmemi rapora ekledim. Kapanış kanıtlarını mevcut listeye göre tamamlayacağım. | #76’nın güncel rapor kopyası için Kübra’nın incelemesini bekliyorum. US-18/19 kontrolü tamam; US-21 ve KKY-27 kontrolü ile ürün kabulleri Kübra’da. Nihai kapanış, gerçekleşen sonuçlara göre yapılacak. |
| Kübra | US-16/17 kabulü tamam. #76’nın güncel raporunu inceler; #63’te US-21’i ve #77’de KKY-27’nin altı senaryosunu bağımsız kontrol eder. Esat’ın US-18 (4/4) ve US-19 (3/3) sonuçlarına göre ürün kabullerini değerlendirir. | US-18/19 için Esat’ı artık beklemiyor; Esat sonuçları 11 Aralık’ta kaydetti. #76 incelemesi son rapor güncellemesi üzerinden yapılacak. Yeni bulgu çıkarsa ilgili yazardan düzeltme ister. |
| Eray | #62 ve #69 incelemeleri tamam. 6 saat kapasitesini 29 Kasım’da teyit etti. Esat’la S1/S2 teslim ve erişim bilgisini netleştirir. 7 Aralık’ta korunmasını istediği eski patch-1 dalını Kadir’le değerlendirir. | US-20 için devir yanıtı beklenmiyor; sorumlu Enes. Eski dal için Kadir’le, teslim bilgisi için Esat’la eşleştirme yapılacak. |
| Esat | KKY-27 için #77’yi açtı, kod kutusu biçimini düzeltti ve Jira’yı Devam Ediyor yaptı. 6 saat kapasitesini ve Daily kayıtlarını yazdı. 11 Aralık’ta US-18 (4/4) ve US-19 (3/3) kontrollerini tamamlayıp #63’ü onayladı. Sonuç dosyalarını kendi gözlemleriyle eşitler. | US-18/19 kontrolü için Enes’i beklemiyor. KKY-27’nin kontrolü ve kabulü için Kübra’yı bekliyor. S1/S2 teslim bilgisini Eray’la netleştirecek. |
| Kadir | Günlüklerini, KKY-27 Review güncellemesini ve retro görüşünü #79’da hazırladı; ben inceleyip rapor dalına birleştirdim. #78 develop → main sürüm PR’ını taslak açtı. Nihai Review ve kapanış kanıtlarını benimle tamamlar. | #79 için incelemem tamamlandı; kayıtları ortak rapora aktardım. #78, kalan çıktıların kabulü ve sprint kapanışı sonrasında değerlendirilecek. Kriz Simülasyonu #2 için kendi sınıf yanıtını paylaşabilir. |
| Enes | US-18/19/21’in tek sürümünü #63’te topladı; #68/#70 kapalı. Esat’ın dört düzeltme isteği tamamlandı ve Esat #63’ü onayladı. US-18 tarih örneği kabulü engellemeyen gösterim notu olarak kaydedildi. Kübra’yla retro görüşlerini toplar. US-20 Product Backlog’da kalır. | US-18/19 için Esat’ın kontrolü tamam. US-21 kontrolü, ürün kabulleri ve #63 incelemesi için Kübra’yı bekliyor. Yeni bulgu çıkarsa düzeltir; retro hazırlığı paralel yürür. |

## 1.4 29 Kasım ara kaydı

| İş | Sorumlu | SP | 29 Kasım durumu | Çıktı ve kontrol |
| --- | --- | --- | --- | --- |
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

## 1.5 Kapasite ve açılış teyidi

| Üye | Ayırabileceği toplam saat | Teyit |
| --- | --- | --- |
| Mert | 6 saat (planlama tahmini) | 29 Kasım: kalan iş yükü tahmini; gerçekleşen süre değil. |
| Kübra | 8 saat | Teyit ettim (27 Kasım). |
| Eray | 6 saat | Teyit ettim (29 Kasım). |
| Esat | 6 saat | Teyit ettim (10 Aralık). |
| Kadir | 6 saat | 8 Aralık: #75’te 6 saat teyit etti. |
| Enes | 12 saat | Teyit ettim (28 Kasım). |

8 Aralık güncel öncelik: US-18 → US-19 → US-21; KKY-27’nin hazırlık ve kontrolü ayrıca sürer. US-20 PO kararıyla Product Backlog’a alındı. Mert’in 6 saati kalan iş yükü tahminidir, gerçekleşen süre değildir. Enes 28 Kasım’da 12 saat, Kübra 27 Kasım’da 8 saat, Eray 29 Kasım’da 6 saat bildirdi. Kadir 8 Aralık’ta #75 ile 6 saat teyit etti. Esat’ın kapasite ve bug eforu kaydı hâlâ bekleniyor.

PO kapsam/iş yükü değerlendirmesi (Kübra, 1 Aralık): Güncel kapsamı 6 Story / 21 SP + 3 bug = 9 iş olarak kabul ediyorum; açılış kaydı (8 iş / 16 SP) ayrı korunur. Enes'teki 15 SP (yaklaşık %71), 12 saatlik kapasitesine göre risklidir. Öncelik sırası US-18 → US-19 → US-21 → US-20. 6 Aralık'ta US-18/19 bulguları hâlâ açıksa US-20'yi Product Backlog'a geri alırım. Ürün kabulünü bağımsız kontrol tamamlandıktan sonra veririm. Ayrıntı: PR #71.

6 Aralık ara değerlendirmesi (Kübra, 8 Aralık'ta kaydedildi): 6 Aralık'ta US-18/19 bulguları açıktı; #63, #68 ve #70 arasında dosya ve sürüm farkları sürüyordu ve Esat'ın bağımsız kontrolü yoktu. 1 Aralık kararıma göre US-20'yi Sprint 4 kapsamından çıkarıp Product Backlog'a alıyorum. Güncel kapsam 5 Story / 16 SP + 3 bug = 8 iş; Enes'teki yük 10 SP. #69'daki taslak ve Eray'ın kontrolü korunur. Karar KKY-18'de kayıtlı.

## 1.6 Tamamlanma kriterleri

1. Çıktı kabul kriterlerini ve kaydedilen PO kararlarını karşılar.
2. Başka bir üye inceler; bulgular düzeltilir ve kontrol sonucu yazılır.
3. PR onaylanıp birleşir; Jira’da çıktı, kontrol ve kabul bağlantısı yer alır.

Kaynaklar: [Kadir’in rapor katkısı ve onayım, PR #79](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/79), [Esat’ın 7/7 bağımsız kontrolü](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/63#issuecomment-7621461695), [KKY-27 çıktısı, PR #77](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/77), [US-20 PO kapsam kararı](https://dagdelen41.atlassian.net/browse/KKY-18).
