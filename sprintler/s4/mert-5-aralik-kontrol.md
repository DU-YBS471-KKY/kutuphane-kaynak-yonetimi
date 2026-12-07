# 5 Aralık kontrol ve işlem kaydım

Mert Seçkin — 5 Aralık 2026 (Türkiye saati), Sprint 4 / Scrum Master.

## Tamamladıklarım

- Kübra’nın #71 PO karar kaydını Jira, ortak rapor ve PR’larla karşılaştırıp onayladım. Bu onay, Story’lerin son ürün kabulü değildir.
- Kadir’in #72 ekindeki dört KKY-28 senaryosunu US-11 O02/O03, KS-11-08/09 ve 19 Kasım üç kitap sınırı kararıyla karşılaştırıp onayladım. Ayrıntılı sonuçları kontrol tablosuna ekledim. Çalışan uygulamada test yapmadım.
- Daha önce bağımsız onay almış #61/#62/#64/#65/#66 ile incelediğim #71/#72’yi develop’a merge commit yöntemiyle birleştirdim. Kaynak dallarının otomatik silindiğini kontrol ettim.
- KKY-29’daki eski inceleme bekleme notumu düzelttim. KKY-28’e kendi bağımsız kontrol sonucumu yazdım. Son ürün kabulü Kübra’da; işleri Done yapmadım.
- Jira sprint açıklamasını ve Trello pano açıklamasını güncel kapsam, PO kararı ve bekleyen kontrollerle eşitledim.
- Ortak raporda görev/bekleme tablosunu, Review takibini, dal ve risk takibini, kendi Daily satırlarımı güncelledim. Geçmiş açılış kapsamını korudum.

## KKY-28 bağımsız kontrolüm

Kontrol yöntemi belge ve ekran akışı karşılaştırmasıdır. Senaryo verileri 3 Aralık örneğini kullanır; benim inceleme tarihim 5 Aralık’tır. Sprint 3’ün 46 kontrolüne eklenmedi; Sprint 4 bug takibidir.

| Senaryo | Baktığım bölüm ve bulgu | Sonuç |
|---|---|---|
| KKY28-01 | US-11 O02 / KS-11-08: aktif ödünç 3 iken uyarı ve ret var. Kopya barkodu alanı açılmıyor; kayıt ve stok değişmiyor. | Belge/akış uyumlu |
| KKY28-02 | KKY-28 eki: başka görevlinin K-282 ödüncünden sonra sayı yeniden 3 okunuyor. K-281 reddediliyor; müsait sayı yalnız K-282 için 2’den 1’e düşüyor. | Belge/akış uyumlu |
| KKY28-03 | US-11 O03 / KS-11-09: iki aktif ödünçten üçe geçiş, Müsait → Ödünçte değişimi ve 3 Aralık + 15 gün = 18 Aralık iade tarihi tutarlı. | Belge/akış uyumlu |
| KKY28-04 | O02 / KKY-28 eki: önceki başarılı ödünçten sonraki deneme sınır dolu olduğu için reddediliyor; K-282 için yeni kayıt oluşmuyor. | Belge/akış uyumlu |

Açık bulgu görmedim. Uygulamada teknik hata giderildiği veya çalışma zamanı testinin geçtiği iddiası yoktur. Son ürün kabulünü Kübra kaydeder.

## Birleştirme kaydı

| PR | Bağımsız onay | Birleşen commit |
|---|---|---|
| #61 | Kübra | 172285bdd2636ab0debd918c42f47181bb7d12b4 |
| #62 | Eray ve Kadir | f7ec88c65c7d6be9204cf829d1f92841faf2aba0 |
| #64 | Kadir | 7630f0ed65e3b2cd5a6858683d51f61ebded45d3 |
| #65 | Kübra | 98dbeb97300ae2142994e2ad387f834f23bbbc30 |
| #66 | Kübra | 68d6dd397efc9efc994fcd4b7d85969892087fb2 |
| #71 | Mert | 50922fb05671e444331d6ec9ddcff944e57f7315 |
| #72 | Mert | 3b26c533ba4f6e1e4aa34984b4f084c7d4a85569 |

Birleşmeler 5 Aralık 2026 Türkiye saatindedir. GitHub UTC kaydındaki 4 Aralık 21.xx, Türkiye’de 5 Aralık 00.xx’tir.

## Günlük doğruluğu

28 ve 30 Kasım ile 2 ve 4 Aralık’ta projede çalışmadım. Bu günlere çalışma veya süre uydurmadım. 1, 3 ve 5 Aralık gerçek kontrol/işlem kayıtlarımı ekledim. 6 saat, önceki kalan iş yükü tahminimdi; gerçekleşen çalışma süresi değildir. Diğer üyelerin Daily ifadelerini kendi adlarına değiştirmedim.

US-21 için Enes’in 1 Aralık günlüğündeki Devam Ediyor ifadesi, 5 Aralık Jira To Do / Trello Backlog görünümüyle eşleşmiyor. Günlük/pano eşitlemesi Enes’te. Bu fark son ürün kabulü anlamına gelmez.

## Benden sonraki adım

Güncel rapor ve kontrol sonuçları tek rapor dalından Kübra’nın bağımsız incelemesine sunulur. KKY-29’un son ürün kabulü de Kübra’da. 6 Aralık PO kapsam kararını, sonrasında kapanış kanıtlarını takip edeceğim. Başkalarının teyit, kontrol veya ürün kabulünü onlar adına kaydetmedim.

[KKY-28 incelemem](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/72#pullrequestreview-6197110435) ve [PO kaydı incelemem](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/71#pullrequestreview-6197118281).
