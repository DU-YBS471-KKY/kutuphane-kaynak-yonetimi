# Sprint 4 Review, risk ve kriz takibi

Mert Seçkin — 7 Aralık 2026. Sprint 4 ara kaydı; sprint kapanış raporu değildir.

| Sprint | Sprint 4 |
| :---- | :---- |
| **PO** | Kübra Şen |
| **SM** | Mert Seçkin |
| **Hazırlayan / takip** | Kadir; Jira grafik ve takip bilgileri Mert |

## **3.1 Hedef değerlendirmesi**

7 Aralık ara kontrolüm: Sprint aktif, kapanış sonucu henüz yok. Kübra’nın onayladığı #73’ü develop’a birleştirdim. KKY-28 ve KKY-29’un 5 Aralık PO kabulleri Jira’da kayıtlı; iki bug’ı 7 Aralık’ta Done yaptım. KKY-29’un beş gözlemini Kübra’ya atıfla dosyalara aktardım. Jira’nın güncel görünümü 4 Done, 4 In Progress ve 1 To Do’dur; Done görünen US-18/19’un kapanış kanıtı eksikliği ayrıca izlenir. US-16/17’nin genel incelemeleri tamam, ancak 12 senaryonun sonuç kaydı Kadir’den bekleniyor. US-18/19 Jira ve Trello’da Done görünse de bağımsız kontrol, PO kabulü ve açık PR’ların kapanış kanıtı eksik; tamamlanmış kabul edilmiş teslim olarak saymadım. #63/#68/#70 dosyalarında kriter, bağlantı ve farklı sürüm tutarsızlıkları sürüyor. Çalışan uygulamada test yapılmadı.

| İş | Çıktı ve PR | Bağımsız kontrol | PO kabulü | Son durum |
| :---- | :---- | :---- | :---- | :---- |
| KKY-23 / US-16 | #62; 5 Aralık develop’a birleşti | Genel incelemeler onaylı; altı senaryonun gözlenen sonuç kaydı Kadir’den bekleniyor | Son kabul kaydı bekleniyor | In Progress; Jira kabul sonrası güncellenecek |
| KKY-24 / US-17 | #62; 5 Aralık develop’a birleşti | Genel incelemeler onaylı; altı senaryonun gözlenen sonuç kaydı Kadir’den bekleniyor | Son kabul kaydı bekleniyor | In Progress; Jira kabul sonrası güncellenecek |
| KKY-16 / US-18 | #63 gereksinim (`docs/gereksinimler/enes-us-18-21-hazirlik.md`), `test/us-18-kontrol.md` ve `tasarim/us-18-ceza-hesabi.md` hazırlandı/güncellendi; kök dizin temizlendi.  | Esat'ın bağımsız kontrolü bekleniyor  | Düzeltme ve bağımsız kontrol sonrası | Jira, Trello ve `test/us-18-kontrol.md` üzerinde `Tamamlandı`; inceleme/kabul bekleniyor  |
| KKY-17 / US-19 | #63 gereksinim (`docs/gereksinimler/enes-us-18-21-hazirlik.md`), `test/us-19-kontrol.md` ve `tasarim/us-19-tahsilat-makbuz.md` hazırlandı/güncellendi.  | Esat’ın bağımsız kontrolü bekleniyor | Kontrol sonrası | Jira, Trello ve `test/us-19-kontrol.md` üzerinde `Tamamlandı`; inceleme/kabul bekleniyor  |
| KKY-18 / US-20 (sorumlu Enes) | #69 develop'a birleşti; `docs/gereksinimler/enes-us-18-21-hazirlik.md`, `test/us-20-kontrol.md` ve `tasarim/us-20-aylik-en-cok-okunanlar-raporu.md` hazırlandı/güncellendi.  | Eray 1 Aralık: kabul kriteri kontrolü ve onay | Son kabul; 6 Aralık kapsam kararı bekleniyor | `Devam Ediyor` (öncelik sırasında en sonda; 6 Aralık kuralı takip ediliyor)  |
| KKY-26 / US-21 | #63’te yeni paylaşım taslağı, #70’te ayrı US-21 sürümü ve test/us-21-kontrol.md var. 7 Aralık kontrolümde #70’te US-18/19/20 dosyaları da kaldığı ve kriter/senaryo anlamları tam eşleşmediği için Enes’in düzeltmesi bekleniyor.  | Kübra incelemesi / kontrolü bekleniyor  | Bulgular sonrası | `Devam Ediyor`; kontrol dosyası ve pano durumu eşitlendi  |
| KKY-27 | fix/kky-27-baslik-arama dalında çözüm eki ve altı senaryo hazır; PR henüz yok | Henüz yok | Hazırlık ve kontrol sonrası | Jira To Do; hazırlık dalında hazır, PR ve bağımsız kontrol bekliyor |
| KKY-28 | #72; 5 Aralık develop’a birleşti | Mert, 5 Aralık: 4/4 belge ve akış kontrolü uyumlu | Kübra, 5 Aralık: PO kabulü Jira’da kayıtlı | Done — 7 Aralık; belge/akış kapsamında kapandı |
| KKY-29 | #61; 5 Aralık develop’a birleşti | Kübra, 5 Aralık: 5/5 belge/akış kontrolü uyumlu; gözlemleri 7 Aralık’ta dosyaya aktardım | Kübra, 5 Aralık: PO kabulü Jira’da kayıtlı | Done — 7 Aralık; sonuç aktarımı rapor dalında |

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
| R07 | Paylaşım kararı ile uygulama çıktısı ve kontrolün eşleşmesi | 12 | 7 Aralık SM kontrolüm: #70’te US-18/19/20 dosyaları da var; #63/#70 arasında tasarım ve senaryo sürümleri farklı. Enes dosyaları ve eşleştirmeleri düzeltir; Kübra sonra kontrol ve ürün kabulünü kaydeder.  |
| R08 | S1/S2 teslim bağlantıları ve hocanın erişim teyidi | 8 | Eray ve Esat geçmiş teslim bilgisini iletir; bağlantıları ben eşleştiririm. |
| R09 | US-20’nin eklenmesiyle 21 SP ve üç puanlanmamış bug; Enes’te 15 SP ve kapasite teyitlerinin eksikliği nedeniyle hedefin gecikmesi | 12 (O3 × E4) | US-18 (KKY-16) ve US-19 (KKY-17) Tamamlandı durumuna alındı; US-20 ve US-21 için tasarım ve kontrol kayıtları hazırlandı; öncelik sırası US-18 -\> US-19 -\> US-21 -\> US-20 doğrultusunda inceleme ve kapasite/efor takibi sürüyor.  |

Ortak defterin S3 kapanış kopyası PR #64’te. R09 açılış skoru 12’dir; 29 Kasım’da Enes’in yükünün 15 SP’ye çıkmasıyla ekipçe yeniden değerlendirilecek. Açılışta US-20 backlog’da tutularak yük 10 SP’ye indirilmişti; iş yeniden eklendiği için bu önlem artık uygulanmıyor. Kübra 1 Aralık’ta kapsamı kabul etti ve 6 Aralık ara kontrolünü kaydetti. 7 Aralık SM kontrolüm: 6 Aralık ara değerlendirmesinin sonucu raporda veya kanallarda ayrı bir karar olarak kayıtlı değil; US-20 Jira’da hâlâ sprint kapsamında. Mevcut önceliği korudum, kapsamı PO adına değiştirmedim. Kübra’dan US-18/19 bulgularına göre US-20’nin kapsamda kalması veya Product Backlog’a dönmesi kararını kaydetmesini bekliyorum.

## **6 KRİZ DEĞİŞİKLİĞİ KAYDI**

| Alan | Sprint 4 takibi |
| :---- | :---- |
| İş | KKY-26 / US-21, Enes, 2 SP |
| Kaynak karar | Eray’ın Sprint 3 sırasında verdiği sınırlı paylaşım kararı geçerlidir. |
| Kapsam | Yalnızca kitap adı ve yazar, kullanıcı onayıyla paylaşılır. |
| Çıktı | Paylaşım ekranı/akışı ve kontrol senaryoları Enes tarafından hazırlanacak. |
| Kontrol ve kabul | Bağımsız kontrol Kübra; Sprint 4 ürün kabulü PO Kübra. Kendi hazırladığı işler ayrıca başka bir üye tarafından incelenir. |
| Durum | 7 Aralık SM kontrolüm: #63’te gereksinimler, yeni tasarımlar ve test/us-21-kontrol.md; #70’te farklı bir US-21 taslağı ve US-18/19/20 dosyaları da bulunuyor. “Yalnız US-21 kaldı” kaydı henüz doğrulanmadı; kriter, senaryo ve bağlantı eşleştirmeleri Enes tarafından tamamlanacak. Sonrasında Kübra’nın kontrolü ve ürün kabulü gerekiyor.  |
| Kopya kayıt | KKY-30’u 29 Kasım’da Enes’in PR #66 teyidine dayanarak KKY-26’nın kopyası olarak sprint dışında kapattım. KKY-26 üzerinden devam edilir; kopya kapanışı tamamlanan ikinci bir teslim sayılmaz. |
