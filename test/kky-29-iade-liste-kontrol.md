# KKY 29 iade sonrası aktif ve geçmiş liste kontrolü

Hazırlayan: Mert Seçkin — 25 Kasım 2026  
Jira: [KKY-29](https://dagdelen41.atlassian.net/browse/KKY-29) | Sprint 4 hazırlığı  
Durum: Kübra Şen’in 5 Aralık bağımsız belge/akış kontrolü ve PO kabulü tamam. Sonuçları Mert Seçkin olarak 7 Aralık’ta Jira’daki kaydından dosyaya aktardım.

## Sorun ve hazırladığım düzeltme

Ders senaryosunda "İade alındı" mesajı görünen kitap öğrencinin Aktif listesinde kalıyor. US-12 ile US-15'i karşılaştırdım: iade edilen kaydın geçmişe geçmesi zaten tanımlı; başarı mesajının ne zaman gösterileceği ve listenin hangi kayıt durumuna göre ayrılacağı ayrıca netleştirilmeli. Çalışan uygulama bulunmadığı için hatanın teknik kök nedeni doğrulanmadı.

US-12'ye iadenin tamamlanması ile başarı mesajının sırasını; US-15'e aktif/geçmiş ayrımının öğrencinin ödünç kaydı üzerinden yapılmasını ekledim. Kopyanın Müsait, Bakımda veya Rezerve olması öğrencinin kapanmış ödüncünü aktif tutmamalı.

## Ortak örnek veri

Veriler ders örneğidir. Öğrenci 2000000091'in Dönüşüm / K-291 kopyası için bir aktif ödünç kaydı vardır. Kayıt 18.11.2026'da açılmıştır; planlanan son gün 03.12.2026'dır. Senaryodaki iade 25.11.2026'da yapılır. Başlangıçta bu kayıt geçmiş listesinde yoktur. Her senaryo başlangıç verisinden ayrı değerlendirilir; diğer öğrenci örnekleri değiştirilmez.

## Yeniden kontrol senaryoları

| Kod | Adımlar | Beklenen sonuç | Kontrol edilecek bölüm | Sonuç |
|---|---|---|---|---|
| KKY29-01 | Görevli K-291'i okutur, Sağlam seçer ve iadeyi tamamlar. Öğrenci Aktif ve Geçmiş sekmelerini yeniler. | Başarı mesajı işlem tamamlanınca görünür. Kayıt Aktif'ten çıkar; Geçmiş'te 25.11.2026 ve İade edildi bilgisiyle bir kez görünür. | US-12 I02 ve KKY-29 eki; US-15 L02 ve KKY-29 eki | Kübra, 5 Aralık: Uyumlu. Başarı mesajı iade tamamlanınca çıkıyor; kayıt Aktif’ten çıkıp Geçmiş’te bir kez görünüyor. |
| KKY29-02 | KKY29-01'den sonra öğrenci listeyi kapatıp yeniden açar ve iki sekmeyi kontrol eder. | Kayıt Aktif'e dönmez; Geçmiş'te ikinci bir kayıt oluşmaz. | US-15 KKY-29 eki | Kübra, 5 Aralık: Uyumlu. Sayfa yeniden açılınca sonuç aynı kalıyor; Geçmiş’e ikinci kayıt eklenmiyor. |
| KKY29-03 | Başlangıçtaki K-291 Hasarlı seçilerek iade edilir, listeler yenilenir. | Kopya Bakımda olur; öğrencinin ödünç kaydı kapanır ve Geçmiş'e geçer. Aktif'te görünmez. | US-12 I03; US-15 L02 ve KKY-29 ekleri | Kübra, 5 Aralık: Uyumlu. Hasarlı iadede kopya Bakımda oluyor; öğrencinin kaydı yine Geçmiş’e geçiyor. |
| KKY29-04 | K-291 için başka öğrencinin aktif rezervasyonu olduğu varsayılır; sağlam iade tamamlanır, listeler yenilenir. | Kopya Rezerve olur; iade eden öğrencinin kaydı Geçmiş'e geçer. Rezerve olması kaydı Aktif'te bırakmaz. | US-12 I05 ve US-15 KKY-29 eki | Kübra, 5 Aralık: Uyumlu. Rezervasyonlu sağlam iadede kopya Rezerve oluyor; kayıt Aktif’te kalmıyor. |
| KKY29-05 | İade tamamlanmadan işlem başarısız olur; öğrenci listeleri yeniler. | Başarı mesajı gösterilmez. Kayıt Aktif'te kalır; tamamlanmış iade gibi Geçmiş'e eklenmez. | US-12 ve US-15 KKY-29 ekleri | Kübra, 5 Aralık: Uyumlu. Başarısız iadede başarı mesajı çıkmıyor; kayıt Aktif’te kalıyor. |

## İnceleme ve kapanış

Kübra Şen, 5 Aralık’ta KKY29-01–05 senaryolarını US-12 I02/I03/I05 ve KKY-29 eki ile US-15 L02 ve KKY-29 eki üzerinden karşılaştırdı; beşini de uyumlu buldu, açık bulgu olmadığını ve PO olarak KKY-29’u kabul ettiğini Jira’ya yazdı. Yukarıdaki Sonuç sütununa onun gözlemlerini, kişi ve kontrol tarihini koruyarak 7 Aralık’ta aktardım. Bu sonuçlar benim yaptığım yeni bir uygulama testi değildir. Bu beş kontrol Sprint 3’ün 46 kontrolüne eklenmedi; Sprint 4 bug takibidir.

Bağımsız kontrol ve PO kabulü tamamdır. Ürün çıktısı PR #61 ile develop’a birleşmiştir; bu değişiklik yeni davranış eklemiyor, mevcut kabulün dosyalara aktarımını kaydediyor. Çalışan uygulamada test yapılmadı ve teknik hatanın giderildiği iddiası yoktur.


## Kaynak ve aktarım

[KKY-29 Jira kaydı](https://dagdelen41.atlassian.net/browse/KKY-29), Kübra Şen’in 5 Aralık bağımsız kontrol ve PO kabulü yorumu. Aktaran: Mert Seçkin, 7 Aralık 2026.
