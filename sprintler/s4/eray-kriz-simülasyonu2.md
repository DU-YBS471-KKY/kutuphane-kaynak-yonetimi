# Kriz Simülasyonu #2 — Bireysel Değerlendirme ve Müdahale Planı

**Ad Soyad:** Eray Yakup Dağdelen  
**Proje:** Kütüphane Kaynak Yönetim Sistemi (YBS 471)  
**Güncel Rol:** Geliştirici (Sprint 1–3 Product Owner)  
**Tarih:** 11 Aralık 2026  

---

## Senaryo Özeti
Dönem projesi ekibinde iki geliştirici, API tasarımında REST mi yoksa GraphQL mi kullanılacağı konusunda anlaşamamaktadır. Tartışma Daily Scrum toplantılarını germekte ve ekip ikiye bölünmüş durumdadır. Sprint Review'a yalnızca 4 gün kalmasına rağmen karar hâlâ netleşmemiştir; Product Owner ise gecikme riskinden endişelenip sürekli durum sormaktadır.

---

## 1. Bu Durumda Tuckman Modelinin Hangi Aşamasındayız?

Bu tablo, Tuckman modelinin **Fırtına / Çatışma (Storming)** aşamasını göstermektedir.

- **Neden bu aşama?** Teknik bir mimari tercih (REST vs. GraphQL) yapıcı bir mühendislik tartışması olmaktan çıkıp ekipte kutuplaşmaya ve Daily Scrum'larda gerginliğe dönüşmüştür. Ekip ikiye bölünmüş, ortak karar alma mekanizması kilitlenmiş ve çalışma ritmi bozulmuştur.
- **Takım dinamiği açısından not:** Ekip daha önce uyumlu çalışıp bu teknik anlaşmazlıkla birlikte tekrar gerilime düştüyse, geçici bir **Storming'e geri dönüş (regresyon)** yaşanıyor demektir. Bu gerilimi kişisel boyuttan çıkarıp nesnel kriterlerle çözmeden **Norming (Normlaşma)** aşamasına geçmemiz mümkün değildir.

---

## 2. Scrum Master Olarak Hangi Çatışma Yönetimi Stratejisini Uygularım?

Bu durumda temel yaklaşımım **İş Birliği Yapma (Collaborating / Problem Çözme)** olur; ancak Sprint Review'a sadece **4 gün** kaldığı için kararın daha fazla uzamasını önlemek adına zaman kutulu (time-boxed) çerçevede **Uzlaşma (Compromising)** seçeneğini de destekleyici olarak kullanırım.

Bu krizde **Kaçınma (Avoiding)** stratejisi teslimatı doğrudan tehlikeye atar, **Baskı / Zorlama (Forcing)** ise ikiye bölünmüş ekipte motivasyonu ve sahiplenmeyi bitirir. Bunun yerine şu somut adımları uygularım:

1. **Tartışmayı Daily Scrum dışına alırım:** Daily Scrum 15 dakikalık senkronizasyon içindir, mimari tartışma yeri değildir. Tartışmayı nazikçe durdurup hemen toplantı sonrasına özel bir karar oturumu koyarım.
2. **Time-boxed teknik karar toplantısı yaparım (30–45 dk):** İki geliştiriciyi (gerekirse diğer geliştiricileri de) bir araya getirip "REST mi, GraphQL mi?" sorusunu kişisel tercihten çıkarıp proje gerçeklerine göre 4 somut kriterde puanlatırım:
   - 4 günlük kalan sürede sorunsuz teslim edilebilirlik,
   - Ekibin mevcut bilgi birikimi ve öğrenme maliyeti,
   - Projemizin mevcut veri/sorgu karmaşıklığı ve bakım kolaylığı,
   - Sprint hedefine etkisi.
3. **Kısa bir Mimari Karar Kaydı (ADR) oluştururum:** Ortak akılla alınan kararı ve gerekçesini tek sayfalık yazılı bir kayda geçiririm. Örneğin; mevcut teslim takvimi ve kaynak yapısı için bu sprintte hızlı ilerlenebilecek seçenekle (ör. REST) devam edilip, ileride karmaşık sorgu ihtiyacı doğarsa diğer yaklaşımın (GraphQL) sonraki fazda yeniden değerlendirilmesi şeklinde hem teknik gerekçeyi hem ekip uzlaşısını güvenceye alırım.

---

## 3. Product Owner'ı Nasıl Yönetirim — Hangi Güç/İlgi Kategorisinde?

- **Güç/İlgi Matrisi Kategorisi:** Product Owner, **Yüksek Güç – Yüksek İlgi (High Power / High Interest)** grubundadır; yani **"Yakından Yönet" (Manage Closely)** stratejisiyle ele alınmalıdır. Ürün kapsamı, önceliklendirme ve Sprint Review kabulünde doğrudan yüksek yetkiye sahip olduğu gibi teslimat takvimi konusunda da en yüksek ilgiye sahip paydaştır.
- **Yönetim yaklaşımım:** İlk 3 sprintte bizzat PO rolünü üstlendiğim için şunu net biliyorum: PO'nun sürekli durum sormasının arkasında çoğu zaman kötü niyet değil, **belirsizlik ve görünürlük eksikliği** vardır. Bu yüzden:
  1. **Şeffaf ama sakin bilgi veririm:** Teknik anlaşmazlığı gizlemeden, ancak detaydaki gerginliği PO'nun üzerine yığmadan durumu paylaşır ve kararın tam olarak ne zaman netleşeceğini (ör. *"Bugün saat 17.00'de karar kesinleşmiş olacak"*) bildiririm.
  2. **Düzenli iletişim ritmi kurarım:** PO'nun gün içinde sürekli geliştiricilere yazıp odaklarını bölmesini engellemek için, günde tek bir kısa durum güncellemesi (veya Jira/Slack üzerinden görünür bir takip notu) üzerinde anlaşırım.
  3. **Kapsam riskini erken konuşurum:** Kalan 4 günde Sprint hedefini etkileyebilecek bir gecikme ihtimali varsa, bunu son güne bırakmadan PO ile paylaşıp kapsam/öncelik esnetme seçeneklerini birlikte değerlendiririm.

---

## 4. Servant Leadership (Hizmetkâr Liderlik) İlkelerinden Hangilerini Kullanırım?

Bu krizi otoriteyle değil, ekibe hizmet ederek çözmek için şu ilkeleri öne çıkarırım:

- **Aktif Dinleme (Listening) ve Empati (Empathy):** İki geliştiricinin de kendi teknik gerekçelerini (ör. REST'in sadeliği veya GraphQL'in esnekliği) savunurken aslında projeyi iyi yapmaya çalıştığını kabul eder, herkesi kesmeden dinleyip duyulduklarını hissettiririm. Aynı empatiyi gecikme stresi yaşayan PO'ya da gösteririm.
- **İkna Etme (Persuasion):** "Ben karar verdim, böyle yapılacak" demek yerine, kalan 4 günlük takvim ve ortak Sprint hedefi üzerinden ekibi kendi rızasıyla ortak bir çözüme yönlendiririm.
- **Farkındalık (Awareness) ve Öngörü (Foresight):** Sorunun sadece teknik bir tercih olmadığını, ekip iletişimini tıkayan bir engele dönüştüğünü erken fark ederim. Karar bugün verilmezse 4 gün sonraki Sprint Review'un riske gireceğini öngörerek süreci zaman kutulu yönetirim.
- **İyileştirme (Healing) ve Topluluk Oluşturma (Building Community):** İkiye bölünmüş ekipte "kazanan–kaybeden" duygusu oluşmasını engellerim. Karar çıktıktan sonra tüm ekibin tek bir hedef etrafında yeniden birleşmesini ve psikolojik güvenliğin korunmasını sağlarım.
- **Engelleri Kaldırma (Removing Impediments):** PO'nun sürekli durum sorma baskısını ekip üzerinden alıp koruyucu bir tampon oluşturur, geliştiricilerin yalnızca üretime odaklanabileceği sakin bir ortam açarım.

---

## Genel Değerlendirme
Kriz anlarında en büyük risk, teknik bir anlaşmazlığın ekip içi güveni zedelemesi ve iletişimin kopmasıdır. Scrum Master bakış açısıyla odaklandığım temel nokta; tartışmayı duygusal zeminden çıkarıp zaman kutulu ve şeffaf bir karar sürecine bağlamak, PO'ya düzenli görünürlük sağlayarak belirsizliği azaltmak ve ekibin 4 gün sonraki Sprint Review'a tek parça halinde odaklanmasını sağlamaktır. 
