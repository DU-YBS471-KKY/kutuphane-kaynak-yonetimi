# Sprint 4: 1 Aralık incelemelerim ve PO kayıtlarım

Hazırlayan: Kübra Şen (PO) | 1 Aralık 2026

Bu kayıtta bana atanan PR incelemelerini, PR #63 kapsam kontrolümü ve Enes'in iş yükü için PO değerlendirmemi tutuyorum. İncelemeler belge kontrolüdür; çalışan bir uygulamada test yapılmadı. Ekip arkadaşlarımın "Sonuç" sütunlarına dokunmadım.

## PR incelemelerim

| PR | Konu | Kontrol ettiğim | Sonucum |
|---|---|---|---|
| #61 | KKY-29 iade sonrası liste akışı (Mert) | US-12 ve US-15 ekleri, 5 senaryo. Başarı mesajı iade tamamlanınca gösteriliyor; aktif/geçmiş ayrımı ödünç kaydına göre yapılıyor. US-12 I02, I03, I05 ve US-15 L02 ile tutarlı. | Uyumlu, onayladım |
| #65 | Sprint 4 rol devri ve ortak rapor (Mert) | Planning, README ve kapsam kayıtları Jira sprint açıklamasıyla aynı: açılış 8 iş / 16 SP, güncel 9 iş / 21 SP, Enes'te 15 SP, öncelik sırası. | Uyumlu, onayladım |
| #66 | Enes'in 28 Kasım durum kaydı | Kapsam (4 Story / 15 SP), 12 saat kapasite ve KKY-30 kopya bilgisi Jira ile aynı. Dosyanın ilk satırında kullanılmayan bir ek bağlantısı kalmış; içerikte sorun yok. | Uyumlu, onayladım |
| #70 | US-21 paylaşım taslağı (Enes) | Kitap adı/yazar sınırı ve kullanıcı onayı Eray'ın kararıyla uyumlu. Ancak: `test/us-21-kontrol.md` dosyası yok (bağlantı kırık); KKY-26'nın 3. kriteri (harici hesap bağlama ekranı yok) eşleşme tablosunda yok; KS-21 numaraları #63'teki senaryolarla farklı; PR'da #67–69'un US-18/19/20 dosyaları da var. | Düzeltme bekliyor |

## PR #63 kapsam kontrolüm

| No | Bulgu | Beklediğim |
|---|---|---|
| K-01 | Jira anahtarları karışmış: belgede US-18 KKY-18, US-20 KKY-16 yazıyor. Jira'da US-18 KKY-16, US-20 KKY-18. Bağlantılar da yanlış Jira adresine (duybs471) gidiyor. | Anahtar ve bağlantılar dagdelen41.atlassian.net'teki kayıtlarla eşitlensin. |
| K-02 | US-18 belgede 3 SP, Jira'da 5 SP. Belgedeki toplam 13 SP, Jira'daki 15 SP ile tutmuyor. | Puanlar Jira ile aynı olsun. |
| K-03 | KS numaraları üç dosyada farklı anlamda: KS-20 ve KS-21 hazırlık belgesinde, senaryo dosyasında ve #70'te başka kontrolleri gösteriyor. | Tek numaralandırma; her KS tek bir kontrolü göstersin. |
| K-04 | `us-18-21-ekran-ve-senaryolar.md` kök dizinde. | `test/` altına taşınsın, tasarım dosyalarındaki bağlantılar buna göre düzeltilsin. |
| K-05 | Kapsam açılış (8 iş / 16 SP) ve güncel (9 iş / 21 SP) olarak ayrılmamış. | Planning kaydındaki gibi iki satır olarak yazılsın. |

US-18'in 1. ve 3. kriterindeki ifadeler de netleşmeli ("dolaylı kitap", "iade tutarı sıfır"). Bunları kriter değişikliği olarak değil, yazım düzeltmesi olarak bekliyorum. US-21'in Epic'i belgede ve Jira'da KKY-14 Ceza ve Rapor olarak aynı; bu konuda fark kalmamış.

## PO değerlendirmem: kapsam ve Enes'in iş yükü

- Güncel kapsamı 6 Story / 21 SP + 3 hata = 9 iş olarak kabul ediyorum. Açılış kaydı (8 iş / 16 SP) olduğu gibi korunur.
- Enes'te 15 SP var: ekibin Story puanlarının yaklaşık %71'i, bildirdiği kapasite 12 saat. Yük yüksek; bunu risk olarak kaydediyorum.
- US-20 sprint hedefinin parçası değil ve en düşük öncelikte kalıyor. Enes'in öncelik sırası: US-18 → US-19 → US-21 → US-20.
- Ara kontrol 6 Aralık: US-18 ve US-19'un açık bulguları kapanmamışsa US-20'yi Product Backlog'a geri alırım. Sprint hedefi bu durumdan etkilenmez.
- Ürün kabulünü her Story için bağımsız kontrol bitip bulgular kapandıktan sonra Jira'ya yazacağım. Açık bulgusu olan PR birleştirilmez.
