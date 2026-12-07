# KKY-27 Başlıkla arama kontrol senaryoları

Hazırlayan: Esat Kor | 07 Aralık 2026
Jira: KKY-27 (Hata) | Sprint 4 | İlgili kayıt: KKY-15 (US-05)

Ön koşul: Kataloğda "Suç ve Ceza" kitabı kayıtlıdır ve kayıt ekranında başlık "Suç ve Ceza" olarak girilmiştir. Bu bir kontrol belgesidir; sonuç sütunu bağımsız kontrolden sonra işlenecektir.

| Kod | Kriter | Kontrol girdisi ve adım | Beklenen sonuç | Sonuç |
| :--- | :--- | :--- | :--- | :--- |
| KS-27-01 | KR-27.1, KR-27.2 | Arama kutusuna "Suç ve Ceza" (tam başlık) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı sonuç tablosunda listelenir. | Bekliyor |
| KS-27-02 | KR-27.2 | Arama kutusuna "Suç" (başlığın bir parçası) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı listelenir. | Bekliyor |
| KS-27-03 | KR-27.3 | Arama kutusuna "suç ve ceza" (küçük harf) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı listelenir. | Bekliyor |
| KS-27-04 | KR-27.4 | Arama kutusuna "suc ve ceza" (Türkçe karaktersiz) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı listelenir. | Bekliyor |
| KS-27-05 | KR-27.5 | Arama kutusuna "   Suç ve Ceza   " (baş ve sonda boşluk) yazılıp ARA seçilir. | "Suç ve Ceza" kitabı listelenir. | Bekliyor |
| KS-27-06 | KR-27.6 | Arama kutusuna "Olmayan Bir Kitap" yazılıp ARA seçilir. | "Aradığınız kriterlere uygun kitap bulunamadı." uyarısı gösterilir. | Bekliyor |
