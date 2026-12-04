# Sprint 4 Review, risk ve kriz takibi

Mert Seçkin — 5 Aralık 2026. Sprint 4 ara kaydı; kapanış raporu değildir.

| Sprint | Sprint 4 |
| :---- | :---- |
| **PO** | Kübra Şen |
| **SM** | Mert Seçkin |
| **Hazırlayan / takip** | Kadir; Jira grafik ve takip bilgileri Mert |

## **3.1 Hedef değerlendirmesi**

Sprint aktif; kapanış sonucu henüz yok. 5 Aralık’ta #61, #62, #64, #65, #66, #71 ve #72 develop’a birleşti. #62 için Eray ve Kadir’in, #61 için Kübra’nın incelemeleri tamam. KKY-28’in dört senaryosunu kabul kriterleri ve belge akışıyla karşılaştırdım; açık bulgu görmedim ve #72’yi onayladım. Çalışan uygulamada test yapılmadı. Ürün kabulü Kübra tarafından ayrıca kaydedilecek; Jira’da Done iş yok. #63/#70’in düzeltmeleri ve Esat’ın US-18/19 kontrolü bekleniyor.

| İş | Çıktı ve PR | Bağımsız kontrol | PO kabulü | Son durum |
| :---- | :---- | :---- | :---- | :---- |
| KKY-23 / US-16 | #62; 5 Aralık develop’a birleşti | Eray 27 Kasım, Kadir 3 Aralık: onay | Son kabul kaydı bekleniyor | In Progress; Jira kabul sonrası güncellenecek |
| KKY-24 / US-17 | #62; 5 Aralık develop’a birleşti | Eray 27 Kasım, Kadir 3 Aralık: onay | Son kabul kaydı bekleniyor | In Progress; Jira kabul sonrası güncellenecek |
| KKY-16 / US-18 | #63 gereksinim; #67 birleşti; ortak dosyalar eşitlenecek | Esat bekleniyor; anahtar/puan/senaryo bulguları açık | Düzeltme ve bağımsız kontrol sonrası | In Progress; Enes düzeltir |
| KKY-17 / US-19 | #68 açık; taslaklar #69 ile develop’a da girdi | Esat’ın bağımsız kontrolü bekleniyor | Kontrol sonrası | In Progress; US-18’e bağlı |
| KKY-18 / US-20 (sorumlu Enes) | #69 develop’a birleşti | Eray 1 Aralık: kabul kriteri kontrolü ve onay | Son kabul; 6 Aralık kapsam kararı bekleniyor | In Progress; en düşük öncelik |
| KKY-26 / US-21 | #70 açık; yalnız US-21 kalmalı | Kübra: kontrol bağlantısı, 3. kriter ve senaryo eşleştirmesi açık | Bulgular sonrası | To Do; günlükteki ilerleme kaydıyla eşitlenecek |
| KKY-27 | Çözüm ve senaryo çıktısı henüz görülmedi | Henüz yok | Hazırlık ve kontrol sonrası | To Do; Esat başlar |
| KKY-28 | #72; 5 Aralık develop’a birleşti | Mert, 5 Aralık: 4/4 belge ve akış kontrolü uyumlu | Kübra’nın son kabulü bekleniyor | In Progress; uygulama testi yapılmadı |
| KKY-29 | #61; 5 Aralık develop’a birleşti | Kübra 1 Aralık: 5 senaryo için belge/akış uyumu ve onay | Kübra’nın son kabul kaydı bekleniyor | In Progress; uygulama testi yapılmadı |

## **3.2 Demo ve geri bildirim**

| Kimden | Bulgu veya geri bildirim | Yapılan işlem |
| :---- | :---- | :---- |
|  |  |  |
|  |  |  |

## **3.3 Kapanış ekleri**

Gerçek kapanıştan sonra Sprint Report ve Burndown görüntüleri eklenecek. Contributors görünümünde dal, tarih aralığı ve çekim tarihi yazılacak. Velocity ve Cumulative Flow kanıtlarını final raporu için ayrıca takip edeceğim. 5 Aralık takip notum: Kadir’in 42 birleşmiş dalı temizlemesinden sonra onaylı yedi PR’ı birleştirdim; kaynak dalları otomatik silindi. Kontrolde 7 dal kaldı (main, develop, üç açık PR dalı ve sahiplerine sorulacak iki eski dal). Güncel rapor değişiklikleri tek docs/sprint-4-rapor dalında incelenecek; günlük başına yeni dal açılmayacak. Sprint tamamlandığında develop → main aktarımı ve sürüm etiketi Kadir’le kontrol edilerek hazırlanacak.

## Risk takibi

Enes ortak Risk Kayıt Defteri’ni takip eder. Sprint 3’ün sekiz risk kaydı kapanış raporunda korunuyor. Sprint 4’te özellikle aşağıdaki kayıtların sonucu güncellenecek. Mevcut skorlar değiştirilmedi; R09 açılış için benim eklediğim değerlendirmedir.

| Risk | Takip konusu | Skor | Sorumlu ve sonraki adım |
| :---- | :---- | :---- | :---- |
| R07 | Paylaşım kararı ile uygulama çıktısı ve kontrolün eşleşmesi | 12 | Enes tasarım/senaryoyu hazırlar; Kübra kontrol ve ürün kabulünü takip eder. |
| R08 | S1/S2 teslim bağlantıları ve hocanın erişim teyidi | 8 | Eray ve Esat geçmiş teslim bilgisini iletir; bağlantıları ben eşleştiririm. |
| R09 | US-20’nin eklenmesiyle 21 SP ve üç puanlanmamış bug; Enes’te 15 SP ve kapasite teyitlerinin eksikliği nedeniyle hedefin gecikmesi | 12 (O3 × E4) | Kategori Takvim/Kapasite. Kübra öncelik/kapsamı, ben kapasite teyidini takip ederim. Üyeler süre ve bug eforlarını bildirir. |

Ortak defterin S3 kapanış kopyası PR #64’te. R09 açılış skoru 12’dir; 29 Kasım’da Enes’in yükünün 15 SP’ye çıkmasıyla ekipçe yeniden değerlendirilecek. Açılışta US-20 backlog’da tutularak yük 10 SP’ye indirilmişti; iş yeniden eklendiği için bu önlem artık uygulanmıyor. Kübra 1 Aralık’ta kapsamı kabul etti ve 6 Aralık ara kontrolünü kaydetti. Ben kapasite, bug eforları ve bu kontrolün sonucunu takip edeceğim.

## **6 KRİZ DEĞİŞİKLİĞİ KAYDI**

| Alan | Sprint 4 takibi |
| :---- | :---- |
| İş | KKY-26 / US-21, Enes, 2 SP |
| Kaynak karar | Eray’ın Sprint 3 sırasında verdiği sınırlı paylaşım kararı geçerlidir. |
| Kapsam | Yalnızca kitap adı ve yazar, kullanıcı onayıyla paylaşılır. |
| Çıktı | Paylaşım ekranı/akışı ve kontrol senaryoları Enes tarafından hazırlanacak. |
| Kontrol ve kabul | Bağımsız kontrol Kübra; Sprint 4 ürün kabulü PO Kübra. Kendi hazırladığı işler ayrıca başka bir üye tarafından incelenir. |
| Durum | PR #63’te gereksinim ve senaryolar, PR #70’te paylaşım taslağı var. Kontrol bağlantıları/numaraları eşitlenecek; tamamlanmış bağımsız kontrol ve PO kabulü henüz yok. |
| Kopya kayıt | KKY-30’u 29 Kasım’da Enes’in PR #66 teyidine dayanarak KKY-26’nın kopyası olarak sprint dışında kapattım. KKY-26 üzerinden devam edilir; kopya kapanışı tamamlanan ikinci bir teslim sayılmaz. |
