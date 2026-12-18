# 3. Sprint 3–4 ve konfigürasyon yönetimi
Mert Seçkin — güncelleme 18 Aralık 2026

## 3.1 Sprint 3: ödünç süreçleri

Sprint 3, 18 Kasım 2026 saat 23.55’te başladı; Esat Kor tarafından 25 Kasım saat 23.36’da kapatıldı. Product Owner Eray Yakup Dağdelen, Scrum Master Esat Kor’du. Kadir’in US-11–13 ödünç verme, iade ve süre uzatma işleri ile Kübra’nın US-14–15 rezervasyon ve ödünç listesi işleri tamamlandı. Sonuç beş Story ve 18/18 Story Point’tir. [Sprint 3 Review](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/sprintler/s3/review.md)

Review kaydını Kadir’in katkılarıyla hazırladım. Kübra, US-11–13 için 25; Kadir, US-14–15 için 21 kontrol kaydetti. Toplam 46/46 belge ve ekran akışı kontrolü uyumluydu. Stok geçişindeki tutarsızlık #59’da düzeltildi, #60’ta yeniden kontrol edildi ve Eray’ın onayıyla birleşti. Burndown’daki son gün düşüşü, Jira durumlarının güncellendiği zamanı gösterir; bütün çalışmanın o gün yapıldığını göstermez.

## 3.2 Sprint 4: bildirimler, ceza ve sınırlı paylaşım

Sprint 4’te Product Owner Kübra Şen, Scrum Master bendim. Sprinti 27 Kasım 2026 saat 23.09’da başlattım; planlanan bitiş 11 Aralık saat 23.55’ti. Gerçek kapanışı 11 Aralık 23.51’de yaptım. Beş Story ve üç bug olmak üzere sekiz iş tamamlandı; tamamlanan Story Point 16, tamamlanmamış sprint işi sıfırdır. [Jira Sprint 4 Report](https://dagdelen41.atlassian.net/jira/software/c/projects/KKY/boards/2/reports/sprint-retrospective?sprint=4)

Kübra US-16–17 bildirim akışlarını, Enes US-18–19 ceza/tahsilat ve US-21 sınırlı kitap paylaşımını hazırladı. KKY-27 Esat’ın, KKY-28 Kadir’in, KKY-29 benim sorumluluğumdaydı. Esat’ın US-18–19 için yedi gözlemini onun kayıtlarına atıfla test dosyalarına aktardım. Kübra US-21 ve KKY-27 için dokuz bağımsız kontrol kaydetti ve ilgili ürün kabullerini verdi. Onaylı #63 ve #77’yi develop’a birleştirip Jira ile Trello’yu eşitledim.

US-20’nin eklenmesiyle ara kapsam 21 SP’ye çıkmış, Enes’in yükü 15 SP olmuştu. Kübra’nın 8 Aralık’ta kaydettiği 6 Aralık kararını uygulayarak US-20’yi Product Backlog’a aldım. Taslağı korundu; Sprint 4’te kabul edilmiş teslim sayılmadı. Kriz talebinden doğan US-21 ise 2 SP’lik sınırlı paylaşımla tamamlandı. Kontroller çalışan uygulama testleri değil, belge ve ekran akışı incelemeleridir.

## 3.3 Konfigürasyon yönetimi ve izlenebilirlik

GitHub’da develop ortak çalışma dalı, main sürüm dalıdır. İşe ait değişiklikler ayrı dallarda hazırlanır ve Pull Request üzerinden incelenir. Bağımsız kontrol, PO kabulü, birleşen çıktı ve pano durumu birlikte izlenir. Bir PR’ın birleşmesi tek başına ürün kabulü sayılmaz. Dal adında kişi veya gün yerine işin adı kullanılır; aynı işin güncellemeleri aynı dalda tutulur.

Kadir, develop’a birleşmiş eski dalları temizledi ve birleşen dalların otomatik silinmesini etkinleştirdiğini bildirdi. #80’in birleşmesinden sonra kaynak dalının otomatik silindiğini doğruladım. PR’lar ve commit geçmişi korunur. Birleşmemiş eski dallar, sahipleriyle içerikleri karşılaştırılmadan silinmez.

Sprint 4 raporu, Review, Daily, Retro, risk/kriz kayıtları ve dokuz ekran görüntüsünü #76 ile develop’a aldım. Kanıtlar Sprint Report, Burndown, Velocity, dönem Cumulative Flow ve Trello görünümünü kapsar. Sprint 3 kanıtları kendi klasöründe korunur. Kanıtların tarih ve seçili sprint bilgileri kapanış kayıtlarıyla eşleştirilir. [Sprint 4 kapanış arşivi](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/tree/develop/sprintler/s4)

## 3.4 Kapanış sonrası takip

15 Aralık’ta Eray’ın #80’de tamamladığı Kriz Simülasyonu #2 yanıtını yeniden inceledim, onaylayıp develop’a birleştirdim. Bu, kapanış sonrası bireysel bir ektir; Sprint 4’ün sekiz işlik sonucuna yeni tamamlanan iş veya SP eklemez. Kurgusal REST/GraphQL senaryosuna verilen yanıtlar gerçek bir teknoloji kararı ya da yapılmış toplantı olarak kaydedilmez. [Eray’ın tamamlanan kriz yanıtı, PR #80](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/80)

15 Aralık’ta taslak olan develop → main aktarımı #78, Kadir tarafından 16 Aralık 2026’da tamamlandı; aynı gün main üzerinde sprint-4 sürümü yayımlandı. Kapanış arşivi ve #80 katkısı bu sürümde yer alır. Bu final bölümü #82 ile ayrı incelemede izlenir. US-20 kabul edilmiş kapsama dahil değildir; taslağı korunur ve yeni plan bekler. Boş Sprint 5 başlatılmamıştır. [Main aktarımı, PR #78](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/78) · [Sprint 4 sürümü](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/releases/tag/sprint-4)

S1/S2 dosyalarının depoda bulunması ve hocanın erişebilmesi ile dersin resmî teslim kaydı ayrı izlenir. Varsa ayrı yükleme bağlantısını Eray ve Esat netleştirecektir. Sonraki teslimde her işin tek güncel PR’ı, kontrol sonucu, PO kabulü ve pano durumu aynı listede gösterilerek kapanışta tekrar aktarım ihtiyacı azaltılır.
