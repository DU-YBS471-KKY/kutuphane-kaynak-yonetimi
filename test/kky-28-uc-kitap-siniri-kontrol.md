# KKY 28 üç kitap sınırı kontrolü

Hazırlayan: Abdülkadir Güneş — 3 Aralık 2026  
Jira: [KKY-28](https://dagdelen41.atlassian.net/browse/KKY-28) | Sprint 4  
Durum: Mert Seçkin’in 5 Aralık belge/akış kontrolü tamam; dört senaryo uyumlu. PO kabulü bekleniyor.

## Sorun ve hazırladığım düzeltme

Mert'in kaydına göre üç aktif ödüncü olan öğrenciye müsait "Sefiller" kitabı ödünç verilebiliyor ve aktif ödünç 4 / 3 görünüyor. Beklenen sonuç işlemin engellenmesi ve üç kitap sınırı uyarısının gösterilmesidir. Sınır Eray'ın 19 Kasım PO kararıdır ve US-11 O02 ile KS-11-08'de tanımlıdır.

US-11'de sınır yalnızca öğrenci kartı okutulduğunda kontrol ediliyordu. Ekran açıkken aynı öğrenciye başka bir kayıt açılırsa bu kontrol yetmiyor. US-11'e "Odunc ver" anında sayının yeniden okunmasını ekledim. Çalışan uygulama bulunmadığı için hatanın teknik kök nedeni doğrulanmadı.

## Örnek veri

Veriler ders örneğidir. Senaryolar 03.12.2026'da değerlendirilir. Her senaryo başlangıç verisinden ayrı değerlendirilir ve diğer öğrenci örnekleri değiştirilmez.

- 2000000008, hesap aktif, gecikmiş kitabı yok, aktif ödünç 3.
- 2000000009, hesap aktif, gecikmiş kitabı yok, aktif ödünç 2.
- "Sefiller" kitabının K-281 ve K-282 kopyaları Müsait, müsait kopya sayısı 2.

## Kontrol senaryoları

| Kod | Adımlar | Beklenen sonuç | Kontrol edilecek bölüm | Sonuç |
|---|---|---|---|---|
| KKY28-01 | Görevli 2000000008'i okutur ve "Sefiller" K-281'i vermeye çalışır. | "Öğrenci aynı anda en fazla 3 kitap alabilir." uyarısı çıkar. Kopya barkodu alanı açılmaz. Kayıt oluşmaz. Aktif ödünç 3 / 3 kalır, K-281 Müsait kalır. | US-11 O02 Aktif ödünç 3 / 3 satırı, KS-11-08 | Mert, 5 Aralık: O02/KS-11-08 ile uyumlu; sınır doluyken alan açılmıyor, kayıt ve stok değişmiyor. |
| KKY28-02 | Görevli 2000000009'u okutur, ekranda 2 / 3 görünür. K-281'i okutur. Ekran açıkken başka bir görevli aynı öğrenciye K-282'yi ödünç verir. İlk görevli "Odunc ver" seçer. | Ödünç anındaki kontrolde aktif ödünç 3 bulunur. Uyarı çıkar, K-281 kaydı oluşmaz. K-281 Müsait kalır. Ekranda 3 / 3 görünür. Müsait kopya sayısı yalnızca K-282 için 1 azalır ve 1 olur. | US-11 KKY-28 eki, O02 | Mert, 5 Aralık: ek yeniden kontrolü tanımlıyor; K-281 reddediliyor, stok yalnız K-282 nedeniyle 2’den 1’e düşüyor. Uyumlu. |
| KKY28-03 | Görevli 2000000009'u okutur, K-281'i okutur ve "Odunc ver" seçer. | Sınır dolmadığı için kayıt oluşur. İade tarihi 18.12.2026 olur. Aktif ödünç 3 / 3 olur. K-281 Ödünçte, müsait kopya sayısı 1 olur. | US-11 O03, KS-11-09 | Mert, 5 Aralık: O03/KS-11-09 ile uyumlu; 2 → 3 ödünç, stok 1, iade 18.12.2026. |
| KKY28-04 | KKY28-03'ten sonra görevli aynı öğrenciyi yeniden okutup K-282'yi vermeye çalışır. | Kart okutulunca uyarı çıkar, kopya barkodu alanı açılmaz. Kayıt oluşmaz. Aktif ödünç 3 / 3 kalır, K-282 Müsait kalır. | US-11 O02, KKY-28 eki | Mert, 5 Aralık: O02 ve ekle uyumlu; ikinci deneme reddediliyor, K-282 için kayıt oluşmuyor. |

## İnceleme ve kapanış

Mert Seçkin — 5 Aralık inceleme notum: Yukarıdaki dört senaryoyu US-11 O02/O03, KS-11-08/09 ve 19 Kasım sınır kararıyla karşılaştırdım. Açık bulgu görmedim; #72’yi onayladım. Sonuç sütunundaki kayıtlar bana aittir. Çalışan uygulamada test yapmadım. Son ürün kabulü Kübra’da; Jira henüz Done değildir. Bu senaryolar Sprint 3'ün 46 kontrolünden ayrıdır ve Sprint 4 bug takibine aittir.

Bağımsız kontrol ve PO kabulü kaydedildikten sonra Jira durumunu buna göre güncelleyeceğim. Bu çalışma uygulamada hatanın giderildiği iddiasını içermez. Dersin belge ve akış çalışması kapsamında hazırlanmıştır.


## Bağımsız inceleme kaydı

[Mert’in 5 Aralık incelemesi](https://github.com/DU-YBS471-KKY/kutuphane-kaynak-yonetimi/pull/72#pullrequestreview-6197110435). PR #72 aynı gün develop’a birleşti.
