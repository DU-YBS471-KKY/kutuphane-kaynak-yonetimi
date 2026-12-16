# KKY-27 Başlıkla arama kontrol senaryoları

Hazırlayan: Esat Kor | 07 Aralık 2026
Jira: KKY-27 (Hata) | Sprint 4 | İlgili kayıt: KKY-15 (US-05)

Ön koşul: Kataloğda "Suç ve Ceza" kitabı kayıtlıdır ve kayıt ekranında başlık "Suç ve Ceza" olarak girilmiştir. Bu bir kontrol belgesidir; sonuç sütunu bağımsız kontrolden sonra işlenecektir.

| Kod | Kriter | Kontrol girdisi ve adım | Beklenen sonuç | Sonuç |
| :--- | :--- | :--- | :--- | :--- |
| KS-27-01 | KR-27.1, KR-27.2 | Arama kutusuna "Suç ve Ceza" (tam başlık) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı sonuç tablosunda listelenir. | Kübra, 11 Aralık: KR-27.1 ve KR-27.2 ile uyumlu. Tam başlık araması kapsamda; kitap listeleniyor. |
| KS-27-02 | KR-27.2 | Arama kutusuna "Suç" (başlığın bir parçası) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı listelenir. | Kübra, 11 Aralık: KR-27.2 ile uyumlu. Başlığın parçası olan "Suç" ile kitap listeleniyor. |
| KS-27-03 | KR-27.3 | Arama kutusuna "suç ve ceza" (küçük harf) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı listelenir. | Kübra, 11 Aralık: KR-27.3 ile uyumlu. Küçük harfli arama aynı sonucu veriyor. |
| KS-27-04 | KR-27.4 | Arama kutusuna "suc ve ceza" (Türkçe karaktersiz) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı listelenir. | Kübra, 11 Aralık: KR-27.4 ve düzeltme sonrası ekran taslağıyla uyumlu. "suc ve ceza" ile kitap listeleniyor. |
| KS-27-05 | KR-27.5 | Arama kutusuna "   Suç ve Ceza   " (baş ve sonda boşluk) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı listelenir. | Kübra, 11 Aralık: KR-27.5 ile uyumlu. Baştaki ve sondaki boşluklar yok sayılıyor. |
| KS-27-06 | KR-27.6 | Arama kutusuna "Olmayan Bir Kitap" yazılıp ARA seçilir. | "Aradığınız kriterlere uygun kitap bulunamadı." uyarısı gösterilir. | Kübra, 11 Aralık: KR-27.6 ile uyumlu. Uyarı metni US-05 taslağı ve KS-05-04 ile aynı. |

## Bağımsız kontrol kaydı

Kübra Şen — 11 Aralık 2026. Sonuç sütunundaki kayıtlar bana aittir. Altı senaryoyu KKY-27 hata kaydı, US-05 kabul kriterleri ve tasarim/us-05-kitap-arama-ekran-taslaklari.md içindeki KR-27.1–KR-27.7 kurallarıyla karşılaştırdım; altısı da uyumlu, açık bulgu yok. Bu bir belge ve akış kontrolüdür; çalışan uygulamada test yapılmadı.
