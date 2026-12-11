# Sprint 4 kapanış kanıtları

Mert Seçkin — 11 Aralık 2026. Bu dosya hazırlık ve takip listemdir; görüntülerin alındığı veya sprintin kapandığı anlamına gelmez.

Sprint 4: **27 Kasım 23.09–11 Aralık 23.55, Türkiye saati**. 11 Aralık kontrolümde kapsam 8 iş / 16 SP; durum 8 Done, 0 In Progress. Ürün işleri tamam; sprint henüz kapatılmadı, bu değerler kapanış raporu yerine geçmez. Sprint bitişi ile dersin final teslim tarihi aynı şey değildir.

## Yönergede istenenler ve ekip ekleri

Dönem Projesi Öğrenci Bilgilendirme dokümanının 2. sayfası Jira Board, rapor ve iş akışı görüntülerini/linklerini; Velocity Chart, Sprint Report ve Cumulative Flow Diagram raporlarını ister. Burndown sprint takibinde kullanılır. Contributors görüntüsü ortak Sprint 4 şablonumuzun ekidir. Bunların hepsinin her sprint için ayrı ekran görüntüsü olarak zorunlu olduğu varsayımını yapmıyorum.

## Alınacak ekranlar ve sıra

| Sıra | Kanıt ve nereden alınacak | Ne zaman / neyi gösterecek | Sorumlu ve durum |
| --- | --- | --- | --- |
| 1 | [Active sprints / Board](https://dagdelen41.atlassian.net/jira/software/projects/KKY/boards/2) | Kapanış değerlendirmesinden sonra, sprinti kapatmadan önce. Sprint adı, kapsam ve gerçek durum sütunları görünür olacak. Devreden iş varsa saklanmayacak. | Ben; nihai görüntü bekliyor. |
| 2 | Jira iş kartı → durum menüsü → iş akışı görüntüsü | Mevcut durumlar ve geçişler okunacak biçimde. Board ile aynı durum adları kullanılacak. Nihai Board kaydıyla birlikte ekleyeceğim. | Ben; görüntü bekliyor. |
| 3 | [Sprint Report](https://dagdelen41.atlassian.net/jira/software/c/projects/KKY/boards/2/reports/sprint-retrospective) | Gerçek sprint kapanışından sonra **KKY Sprint 4** seçilecek. Tamamlanan, tamamlanmayan ve kapsamdan çıkan işler incelenecek; Review bu kayıtla eşitlenecek. | Ben + Kadir’in Review kontrolü; kapanış bekliyor. |
| 4 | [Burndown Chart](https://dagdelen41.atlassian.net/jira/software/c/projects/KKY/boards/2/reports/burndown-chart) | Sprint 4 ve ölçüm birimi görünür olacak. Kapanış sonrası nihai görüntü alınacak. US-20’nin sonradan eklenmesi ve çıkarılması grafiği etkiliyorsa kapsam geçmişi açıklanacak. | Ben; kapanış bekliyor. |
| 5 | [Velocity Chart](https://dagdelen41.atlassian.net/jira/software/c/projects/KKY/boards/2/reports/velocity) | Sprint 4 kapandıktan sonra, tamamlanan sprintlerin gerçek planlanan/tamamlanan SP değerleri görülecek. Aktif sprint görünmüyorsa boş veriden sonuç çıkarılmayacak. | Ben; kapanış bekliyor. |
| 6 | [Cumulative Flow Diagram](https://dagdelen41.atlassian.net/jira/software/c/projects/KKY/boards/2/reports/cumulative-flow-diagram) | Tarih aralığı 27 Kasım–11 Aralık olarak ayarlanacak. Pano ve filtre kapsamı açıklamaya yazılacak; bütün panoyu gösteriyorsa yalnız Sprint 4 grafiği diye sunulmayacak. | Ben; nihai dönem görüntüsü bekliyor. |
| 7 | [GitHub Contributors](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/graphs/contributors) — ekip şablonu Ek 3 | Veri/dal ve tarih kapsamı kontrol edilip açıklanacak. Grafikteki commit sayısı çalışma saati veya tüm katkıların ölçüsü sayılmayacak. Gerekirse PR/commit kayıtlarıyla birlikte okunacak. | Ben; Kadir’le kapsam kontrolü, görüntü bekliyor. |

Raporlara erişim: [Jira Reports](https://dagdelen41.atlassian.net/jira/software/c/projects/KKY/boards/2/reports) → **More reports**. 9 Aralık’ta yukarıdaki dört rapor bağlantısının menüde bulunduğunu kontrol ettim.

## Kapanışta uygulayacağım sıra

1. 11 Aralık’ta Esat’ın US-18/19 için 7/7, Kübra’nın US-21/KKY-27 için 9/9 kontrolünü ve dört PO kabulünü doğruladım; #63/#77’yi birleştirip Jira/Trello’yu eşitledim. Ürün işleri 8 Done / 16 SP olarak tamam. Bitmeyen işi Done yapmayacağım.
2. Kadir’le Review’u güncelleyeceğim; tamamlanan ve devreden işleri, gerçek kapsam değişikliklerini ve mevcut retro aksiyonlarını kaydedeceğim. Bitmeyen işlerin yeni yeri PO kararıyla belirlenecek. Sprintin kapanması her işin zorunlu olarak bitmiş olduğu anlamına gelmez.
3. Aktif Board kanıtını alıp gerçek kapanış işlemini uygun zamanda yapacağım. Şu anda sprinti kapatmıyorum; planlanan bitiş 11 Aralık 23.55.
4. Kapanış sonrası Sprint Report/Burndown/Velocity ve dönem sonu CFD’yi kontrol edip Review eklerini tamamlayacağım. Sprint Report’taki gerçekleşen değerler esas alınacak.
5. Kadir’le develop → main aktarımını ve sürüm etiketini, onaylanmış son çıktılar üzerinden hazırlayacağım. Rapor arşivi için mevcut docs/sprint-4-rapor dalını ve #76’yı kullanacağım; günlük başına yeni dal açmayacağım.

Her görüntünün altında ekran adı, çekim tarihi, sprint/tarih filtresi ve bir cümle gözlem bulunacak. Dosyaları ekran adıyla adlandıracağım (ör. s4-sprint-report.png). Eksik veri, devreden iş veya belge kontrolü ile çalışan uygulama testi arasındaki fark açıkça belirtilecek. Görüntüler alındıktan sonra bu listedeki bekliyor durumlarını ve ortak rapor eklerini güncelleyeceğim.
