# 5. Kalite güvence, test ve bug yönetimi
Abdülkadir Güneş — 18 Aralık 2026

## Kalite yaklaşımı

Projemiz belge odaklı. Çalışan bir uygulama yazmadık. Bu yüzden kaliteyi gereksinim, ekran taslağı, işlem akışı ve kontrol senaryolarını birbiriyle karşılaştırarak kontrol ettik. "Uyumlu" ya da "Geçti" sonucu, belgenin kabul kriterini karşıladığını gösterir. Çalışan yazılım testi anlamına gelmez.

Her Story'nin kontrol senaryoları depodaki test klasöründe duruyor. Bir işi Done yapmak için üç şart aradık. İşi hazırlayan dışında bir üye kontrol etmeli, PO kabul etmeli ve PR develop'a birleşmeli. Kontrolde bulunan farkları PR yorumu, GitHub Issue ya da Jira hata kaydı olarak açtık. Düzeltmeyi aynı işte yeniden kontrol ettik. [Kontrol senaryoları](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/tree/develop/test)

## Sprintlere göre kontrol sonuçları

| Sprint | Kapsam | Kontrol | Sonuç |
| --- | --- | --- | --- |
| Sprint 1 | 5 Story, 15/15 SP | US-01–05 için 17 senaryo hazırlandı. Kübra 27 Ekim'de belgeleri inceledi. | Şifre koşulu, kilit deneme sayısı ve bildirim tercihinde üç fark çıktı. Bildirim tercihi PR #16, kilit kriteri PR #19 ile düzeltildi. |
| Sprint 2 | 5 Story, 18/18 SP | Kübra 17 kabul kriterini ve 25 senaryoyu kontrol etti. | 17/17 kriter uyumlu. F-01 ve F-02 farkları kapandı. |
| Sprint 3 | 5 Story, 18/18 SP | US-11–13 için Kübra 25, US-14–15 için ben 21 senaryo kontrol ettim. | 46/46 uyumlu. Stok geçişi farkı PR #59'da düzeltildi, PR #60'ta yeniden kontrol edildi. |
| Sprint 4 | 5 Story ve 3 hata kaydı, 16 SP | US-16–17 için ben 12, US-18–19 için Esat 7, US-21 ve KKY-27 için Kübra 9, KKY-28 için Mert 4, KKY-29 için Kübra 5 senaryo kontrol etti. | 37/37 uyumlu, açık bulgu yok. US-20 PO kararıyla Product Backlog'a alındı. |

Sprint 2, 3 ve 4'te toplam 108 senaryoyu işi hazırlayan dışında bir üye kontrol etti. Sprint 1'deki 17 senaryonun "Geçti" sonucu dosya sahiplerinin kendi kontrolüdür.

## Hata kayıtları

Jira'da beş hata kaydı var. Kayıtları silmedik, çözüm adımlarıyla birlikte duruyor. KKY-27, KKY-28 ve KKY-29 ders kapsamında verilen hata senaryolarıdır. KKY-25 ve KKY-31 kendi kontrollerimizde bulundu.

| Kayıt | Sorun | Sorumlu | Çözüm ve kontrol | Kapanış |
| --- | --- | --- | --- | --- |
| KKY-25 | US-06'da iade sonrası stok senaryosu eksikti. Kübra'nın Sprint 2'deki F-01 bulgusu, Jira kaydını ben açtım. | Esat | KS-06-04 senaryosu PR #36 ile eklendi. Kübra onayladı. | 2 Kasım |
| KKY-27 | Kayıtlı kitap adıyla arandığında bulunamıyor. | Esat | Başlıkla arama kuralları ve altı senaryo PR #77 ile eklendi. Kübra 6/6 uyumlu buldu. | 11 Aralık |
| KKY-28 | Üç kitap sınırı doluyken dördüncü kitap ödünç veriliyor. | Kadir | Ödünç verme anında aktif ödünç sayısının yeniden okunmasını US-11'e ekledim. PR #72 birleşti, Mert 4/4 uyumlu buldu. | 7 Aralık |
| KKY-29 | İade edilen kitap aktif ödünç listesinde kalıyor. | Mert | İade ve liste kuralları PR #61 ile belgelere işlendi. Kübra 5/5 uyumlu buldu. | 7 Aralık |
| KKY-31 | Rezerve kitap ödünç verilince müsait sayı azalıyor. Sprint 3 kontrolünde Mert buldu, Kübra doğruladı. | Kadir | US-11 ekranı, işlem sırası ve KS-11-11 PR #59 ile düzeltildi. Kübra PR #60'ta 25/25 uyumlu buldu. | Çözüm 25 Kasım, Jira 18 Aralık |

Oturumsuz PDF erişimiyle ilgili F-02 farkı Jira kaydı açılmadan PR #30 ile kapandı. KKY-30 ise KKY-26'nın kopyasıydı ve ayrı teslim sayılmadı. Beş hata kaydının hepsi bağımsız kontrol ve PO kabulünden sonra kapandı. KKY-31'in çözümü ve yeniden kontrolü 25 Kasım'da yapıldı. Jira kaydı 18 Aralık'ta geriye dönük açılıp aynı gün kapatıldı. [Jira KKY panosu](https://dagdelen41.atlassian.net/jira/software/c/projects/KKY/boards/2)

## Değerlendirme

İyi giden taraf şu oldu. Bağımsız kontrol ve PO kabulü olmadan Done yapılan iş sprint sonunda Done olarak kalmadı. Sprint 3'teki stok farkını kapanıştan önce bulduk ve PR #59 ile düzelttik.

Zorlandığımız taraflardan biri Done kuralının bir kez delinmesiydi. US-18 ve US-19, 5 Aralık'ta bağımsız kontrol ve PO kabulü beklenmeden Done yapıldı. Enes 8 Aralık'ta ikisini Devam Ediyor'a geri aldı. 11 Aralık'ta Esat'ın 4/4 ve 3/3 kontrolü ile Kübra'nın kabulünden sonra Mert ikisini yeniden Done yaptı.

Diğer zorluk, kontrol sonuçlarının dosyaya geç yazılmasıydı. Sprint 4'te Esat'ın US-18–19 ve Kübra'nın KKY-29 gözlemlerini Mert sonradan Jira'dan test dosyalarına aktardı. PR #62 incelemem de 3 Aralık'a kaldı. Sprint 3'teki stok farkının Jira kaydını da geç açtık. Kontrolü yapan kişi sonucu aynı gün test dosyasına, bulunan farkı da aynı gün Jira'ya yazmalı. Proje devam ederse prototip üzerinde kullanıcı kabul testi de yapılmalı.

Kaynaklar: [Sprint 2 Review](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/sprintler/s2/review.md), [Sprint 3 Review](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/sprintler/s3/review.md), [Sprint 4 Review](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/sprintler/s4/review.md), [KKY-28 kontrolü](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/test/kky-28-uc-kitap-siniri-kontrol.md).
