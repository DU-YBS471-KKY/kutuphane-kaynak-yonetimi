# US-16 ve US-17 bağımsız belge kontrolüm

Kontrol eden: Abdülkadir Güneş | 8 Aralık 2026  
Kontrol edilen: Kübra'nın PR #62 ile 5 Aralık'ta develop'a giren dosyaları  
Jira: [KKY-23](https://dagdelen41.atlassian.net/browse/KKY-23) US-16 | [KKY-24](https://dagdelen41.atlassian.net/browse/KKY-24) US-17

Kübra'nın US-16 ve US-17 senaryolarını tasarım dosyalarıyla, Jira kabul kriterleriyle ve kendi US-11, US-12, US-13 dosyalarımla karşılaştırdım. PR #62'yi 3 Aralık'ta bu karşılaştırmayla onaylamıştım. Dosyalar o tarihten sonra değişmedi. Bu bir belge kontrolüdür. Gerçek e-posta ya da bildirim gönderilmedi, çalışan uygulamada test yapılmadı.

## US-16 iade hatırlatması

| Kod | Karşılaştırdığım yer | Gözlediğim | Sonuç |
|---|---|---|---|
| KS-16-01 | H01, H02 birinci satır | 03.12.2026 iade için 01.12.2026'da tek hatırlatma oluşuyor. | Uyumlu |
| KS-16-02 | H01 | E-postada yalnız Örnek Kitap A ve 03.12.2026 var. 2000000002'nin kaydı yok. | Uyumlu |
| KS-16-03 | H02 ikinci satır, işlem sırası | Aynı kayıt ve aynı iade tarihi için ikinci hatırlatma oluşmuyor. | Uyumlu |
| KS-16-04 | H02 dördüncü satır | 30.11'de iade edilen kayıt 01.12 taramasında atlanıyor. | Uyumlu |
| KS-16-05 | H02 üçüncü satır, US-13 U02 | Uzatmayla iade tarihi 10.12.2026 oluyor. Hatırlatma 01.12'de değil 08.12'de oluşuyor. US-13'teki 03.12 → 10.12 uzatmasıyla aynı. | Uyumlu |
| KS-16-06 | H02 altıncı satır | 30.11'de iadeye 3 gün var, hatırlatma oluşmuyor. | Uyumlu |

US-16 sonucu 6 senaryonun 6'sı uyumlu.

## US-17 rezervasyon bildirimi

| Kod | Karşılaştırdığım yer | Gözlediğim | Sonuç |
|---|---|---|---|
| KS-17-01 | N02 birinci satır, US-12 I05, KS-14-04 | K-101 sağlam iadede Rezerve oluyor. A'ya bildirim gidiyor, teslim son zamanı 27.11.2026 10:00. Benim I05 ve KS-11-11 verimle aynı. | Uyumlu |
| KS-17-02 | N01, N02 ikinci satır | Bildirimde kitap adı ve teslim bilgisi var. B ve C'ye aynı kopya için bildirim yok. | Uyumlu |
| KS-17-03 | N02 üçüncü satır | Aynı iade ve rezervasyon için ikinci bildirim oluşmuyor. | Uyumlu |
| KS-17-04 | N02 dördüncü satır, US-14 R05 | İptal eden A sıradan çıkıyor, iadeden sonra bildirim B'ye gidiyor. | Uyumlu |
| KS-17-05 | N02 beşinci satır, US-14 KS-14-12 | A 48 saatte gelmeyince rezervasyonu iptal oluyor. B için yeni bildirim ve yeni 48 saat başlıyor. | Uyumlu |
| KS-17-06 | N02 altıncı satır, US-12 I03, US-14 R06 | Hasarlı iadede kopya Bakımda oluyor. Kimseye bildirim yok, A, B ve C sırada kalıyor. | Uyumlu |

US-17 sonucu 6 senaryonun 6'sı uyumlu.

## Notlar

Sonucu etkilemeyen iki not var. İkisini de PR #62 incelememde yazmıştım.

- KS-16-02'ye öğrencinin kendi diğer ödüncü Örnek Kitap B'nin de e-postada olmadığı eklenebilir. 01.12'de bu kayıt da aktif.
- US-16 H02'deki "Kayıt iptal edildi" satırı için US-11 ve US-12'de ödünç kaydı iptali tanımlı değil. Ödünç kaydı yalnız iadeyle kapanıyor. Satır çıkarılabilir ya da neyi kastettiği yazılabilir.

## Özet

| İş | Senaryo | Uyumlu |
|---|---:|---:|
| US-16 | 6 | 6 |
| US-17 | 6 | 6 |
| Toplam | 12 | 12 |

Sonuçları iki test dosyasının Sonuç sütununa işledim. Son ürün kabulünü PO Kübra kaydeder.
