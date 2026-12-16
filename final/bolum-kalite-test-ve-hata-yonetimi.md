# Kalite, kontrol ve hata yönetimi
Abdülkadir Güneş — 16 Aralık 2026

## Kalite yaklaşımı

Proje belge odaklıdır ve çalışan bir uygulama geliştirilmedi. Bu yüzden kalite kontrolü gereksinim, ekran taslağı, işlem akışı ve kontrol senaryolarının birbiriyle karşılaştırılmasıyla yapıldı. "Uyumlu" ya da "Geçti" sonucu, belge ve ekran akışının kabul kriterini karşıladığını gösterir. Çalışan yazılım testi anlamına gelmez.

Her Story için kontrol senaryoları depodaki test klasöründe tutuldu. Bir iş, hazırlayan dışındaki bir üyenin bağımsız kontrolü, PO kabulü ve PR'ın develop'a birleşmesinden sonra Done yapıldı. Kontrolde bulunan farklar PR yorumu, GitHub Issue ya da Jira hata kaydı olarak açıldı. Düzeltme aynı iş için yeniden kontrol edildi. [Kontrol senaryoları](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/tree/develop/test)

## Sprintlere göre kontrol sonuçları

| Sprint | Kapsam | Kontrol | Sonuç |
| --- | --- | --- | --- |
| Sprint 1 | 5 Story, 15/15 SP | US-01–05 için 17 senaryo hazırlandı. Kübra 27 Ekim'de belge tutarlılığını inceledi. | Şifre koşulu, kilit deneme sayısı ve bildirim tercihi için üç fark PO'ya soruldu. Bildirim tercihi PR #16, kilit kriteri PR #19 ile belgelere işlendi. |
| Sprint 2 | 5 Story, 18/18 SP | Kübra 17 kabul kriterini ve 25 senaryoyu bağımsız kontrol etti. | 17/17 kriter uyumlu. F-01 ve F-02 farkları kapandı. |
| Sprint 3 | 5 Story, 18/18 SP | US-11–13 için Kübra 25, US-14–15 için ben 21 senaryo kontrol ettim. | 46/46 uyumlu. Stok geçişi farkı PR #59'da düzeltildi, PR #60'ta yeniden kontrol edildi. |
| Sprint 4 | 5 Story ve 3 hata kaydı, 16 SP | US-16–17 için ben 12, US-18–19 için Esat 7, US-21 ve KKY-27 için Kübra 9, KKY-28 için Mert 4, KKY-29 için Kübra 5 senaryo kontrol etti. | 37/37 uyumlu, açık bulgu yok. US-20 PO kararıyla Product Backlog'a alındı. |

Sprint 2–4'te toplam 108 senaryo, hazırlayan dışındaki bir üye tarafından kontrol edildi. Sprint 1'deki 17 senaryonun "Geçti" sonuçları dosya sahiplerinin belge kontrolüdür.

## Hata kayıtları

Jira'da dört hata kaydı açıldı. Kayıtlar silinmedi ve çözüm adımlarıyla birlikte korunuyor. KKY-27, KKY-28 ve KKY-29 ders kapsamında verilen hata senaryolarıdır. Çalışan bir uygulamadan alınmış hata bulguları değildir.

| Kayıt | Sorun | Sorumlu | Çözüm ve kontrol | Kapanış |
| --- | --- | --- | --- | --- |
| KKY-25 | US-06'da iade sonrası stok güncellemesini kontrol eden senaryo eksik. Kübra'nın Sprint 2 kontrolündeki F-01 bulgusudur, Jira kaydını ben açtım. | Esat | KS-06-04 senaryosu PR #36 ile eklendi. Kübra düzeltmeyi onayladı. | 2 Kasım |
| KKY-27 | Kayıtlı kitap adıyla arandığında bulunamıyor. | Esat | Başlıkla arama kuralları ve altı senaryo PR #77 ile eklendi. Kübra 6/6 uyumlu buldu. | 11 Aralık |
| KKY-28 | Üç kitap sınırı doluyken dördüncü kitap ödünç veriliyor. | Kadir | US-11'e ödünç verme anında aktif ödünç sayısının yeniden okunması eklendi. PR #72 ile birleşti, Mert 4/4 uyumlu buldu. | 7 Aralık |
| KKY-29 | İade edilen kitap aktif ödünç listesinde kalıyor. | Mert | İade ve liste geçişi kuralları PR #61 ile belgelere işlendi. Kübra 5/5 uyumlu buldu, sonuçlar PR #74 ile dosyaya aktarıldı. | 7 Aralık |

Oturumsuz PDF erişimiyle ilgili F-02 farkı Jira hata kaydı açılmadan PR #30 ile kapandı. KKY-30, KKY-26'nın kopyası olarak açılmıştı. Sprint dışında kapatıldı ve ayrı teslim sayılmadı. Dört hata kaydının dördü de bağımsız kontrol ve PO kabulünden sonra kapandı. [Jira KKY projesi](https://dagdelen41.atlassian.net/jira/software/c/projects/KKY/boards/2)

## Değerlendirme

İyi giden taraf, hiçbir işin bağımsız kontrol ve PO kabulü olmadan Done yapılmamasıdır. Sprint 3'teki stok farkı birleşmeden önce bulundu ve aynı işin PR'ında kapandı. Sprint 4'teki üç hata kaydı ayrı düzeltme dallarında çözülüp bağımsız kontrolden geçti. Kontrol sonuçlarının sprint sonunda tek tabloda toplanması Review hazırlığını kolaylaştırdı.

Zorlanılan taraf, kontrol sonuçlarının dosyaya geç işlenmesidir. Sprint 4'te Esat'ın US-18–19 ve Kübra'nın KKY-29 gözlemlerini Mert, Jira'dan test dosyalarına sonradan aktardı. PR #62 incelemem de 3 Aralık'a kaldı. Kontrolü yapan kişinin sonucu aynı gün kendi test dosyasına yazması gerekiyor.

Sınırlılık olarak, bütün kontroller belge ve ekran akışı üzerinedir. Proje bir sonraki aşamaya geçerse prototip üzerinde kullanıcı kabul testi yapılmalı ve hata kayıtları gerçek ekran çıktısıyla desteklenmelidir.

Kaynaklar: [Sprint 2 Review](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/sprintler/s2/review.md), [Sprint 3 Review](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/sprintler/s3/review.md), [Sprint 4 Review](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/sprintler/s4/review.md), [KKY-28 kontrolü](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/blob/develop/test/kky-28-uc-kitap-siniri-kontrol.md).
