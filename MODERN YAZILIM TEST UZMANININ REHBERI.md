# **MODERN YAZILIM TEST UZMANININ REHBERİ**

## **Giriş**

21.yüzyılda yazılım geliştirme hızla değişmiş, bu değişime uyum sağlayan test uzmanlarının    rolü de çeşitlenmiştir. Artık test etmek yalnızca hataları bulmak değil; kaliteyi sağlamak, riskleri yönetmek ve kullanıcı deneyimini optimize etmek anlamına gelmektedir. Bu rehber, çağdaş yazılım test endüstrisinde başarılı olmak için gerekli bilgi ve becerileri öğretmek amacıyla hazırlanmıştır.

---

# **BÖLÜM 1: YAZILIM TEST UZMANININ TEMELLERİ**

## **1.1 Test Nedir?**

Yazılım testi, bir yazılım ürününün gereksinimlerine uygunluğunu doğrulamak ve değerlendirmek amacıyla, kontrollü bir ortamda yazılımın çalıştırılması sürecidir. Test etme yalnızca hata bulmayı değil; riskleri azaltmayı, kalite güvencesi sağlamayı ve paydaşlara güven vermeyi amaçlayan bir faaliyettir.

---

## **1.2 Test Uzmanının Rolü ve Sorumlulukları**

Test uzmanının görevleri, yazılımın yalnızca işlevsel olup olmadığını kontrol etmekle sınırlı değildir. Başlıca sorumlulukları şunlardır:

* Gereksinim analizi yapmak ve kalite kriterlerini belirlemek

* Test planları ve test senaryoları geliştirmek

* Otomasyon testleri yazmak ve bakımını yapmak

* Hataları raporlamak ve takip etmek

* Performans testlerini planlamak ve koordine etmek

* Güvenlik testlerini gerçekleştirmek

## **1.3 Test Türleri**

Her test türünün kendine özgü avantajları ve kullanım alanları vardır. 

---

### **Fonksiyonel Testler**

Yazılımın tanımlanan işlevleri doğru şekilde yerine getirip getirmediğini kontrol eder.

**Örnek:**  
 Bir sosyal ağ uygulamasında; post yazma, beğeni, yorum yapma ve paylaşma fonksiyonlarının doğru çalışıp çalışmadığını test edersiniz. Tüm bu aksiyonların beklendiği gibi gerçekleşip gerçekleşmediğini doğrularsınız.

**Avantajları:**

* Yazılımın gerçek senaryolarda işleyip işlemediğini test eder.

* Kullanıcı bakış açısından testler yürütülür.

* İş gereksinimlerinin karşılanıp karşılanmadığını doğrulayan en etkili test türüdür.

**Ne zaman kullanılır:**  
Modüller tamamlandıktan sonra, entegrasyon testlerinden sonra ve ürünün release haftalarında yapılır.

---

### **Entegrasyon Testleri**

Farklı modüllerin bir arada doğru şekilde çalışıp çalışmadığını doğrular.

**Örnek:**  
Bir mobil uygulamada, giriş (login) modülü ile profil modülünün birlikte çalışıp çalışmadığını kontrol edersiniz. Kullanıcı giriş yaptıktan sonra profil sayfasında doğru bilgilerin görüntülenip görüntülenmediğini test edersiniz.

**Avantajları:**

* Modüller arasındaki iletişimi test eder.

* Gerçek veri akışını ve bağlantıları doğrular.

* Sistem seviyesindeki sorunları erken aşamada yakalar.

**Ne zaman kullanılır:**  
Birim testlerden sonra, birbiriyle ilişkili modüllerin tamamlanmasının ardından yapılmalıdır. CI/CD pipeline’larında genellikle otomatik olarak çalıştırılır.

---

### **Birim Testleri**

Yazılımın en küçük bileşenlerinin (fonksiyon, metod vb.) bağımsız olarak doğru çalışıp çalışmadığını test eder.

**Örnek:**  
 Bir giriş (login) fonksiyonunun birim testinde, yalnızca bu fonksiyonun doğru kullanıcı adı ve şifre kontrolü yapması ve doğru sonuç döndürmesi test edilir. Veritabanı gibi diğer bileşenler mock vs stub ile simüle edilir.

**Avantajları:**

* Hataları çok erken aşamada yakalar.

* Kodun belirli bölümlerinin doğru çalıştığını garanti eder.

* Refactoring (kodu iyileştirme ) sırasında güvenli bir altyapı sağlar.

* Test yazımı uzun vadede geliştirme hızını artırır.

**Ne zaman kullanılır:**  
Yazılım geliştirme süreci boyunca, her fonksiyon yazıldıktan hemen sonra yapılmalıdır. TDD (Test-Driven Development) yaklaşımında ise koddan önce yazılır.

---

### **Sistem Testleri**

Tüm sistemi bir bütün olarak test ederek gereksinimlerin karşılanıp karşılanmadığını doğrular.

**Örnek:**  
 Bir e-ticaret uygulamasında; ürün arama, filtreleme, favorilere ekleme, sepete ürün ekleme, ödeme ve sipariş tamamlama gibi tüm işlevlerin birlikte sorunsuz çalıştığını doğrularsınız.

**Avantajları:**

* Tüm sistemin genel işleyişini kontrol eder.

* Gerçek ortamda çalışabilirliği görmeyi sağlar.

* Daha düşük seviyeli testlerde kaçan hataları yakalar.

**Ne zaman kullanılır:**  
Tüm bileşenler entegre edildikten sonra, ürün hazır hale gelmeden önce yapılmalıdır. UAT (User Acceptance Testing) ve production deployment öncesinde uygulanır.

---

### **Kabul Testleri**

Son kullanıcıların veya ürün sahiplerinin, yazılımın beklentileri karşılayıp karşılamadığını doğruladığı testlerdir.

**Örnek:**  
Bir haber sitesinde kayıt formunun doğru çalışıp çalışmadığını test ederek; kullanıcının formu doldurması, göndermesi ve geri dönüş sayfasını görüntülemesini doğrularsınız.

**Avantajları:**

* Yazılımın gerçek kullanım koşullarında test edilmesini sağlar.

* Ürünün müşteri beklentilerini karşılayıp karşılamadığını doğrular.

* İş mantığı ile kullanıcı deneyimini birlikte değerlendirir.

**Ne zaman kullanılır:**  
Yazılım geliştirme sürecinin sonunda, ürün müşteriye sunulmadan önce veya sprint sonunda ürün sahibi tarafından yapılır.

---

## **1.3.2 Test Türleri – Özet Tablo**  

| Test Türü | Seviye | Amaç | Ana Odak Noktaları | Ne Zaman Yapılır |
| ----- | :---- | :---- | :---- | :---- |
| Fonksiyonel Testler | Orta / Yüksek | İşlevlerin doğru çalışması | Kullanıcı aksiyonları, beklenen sonuçlar | Modüller tamamlandıktan sonra |
| Entegrasyon Testleri | Orta  | Modüller arası iletişim | API çağrıları, veri akışı | Birim testlerden sonra |
| Birim Testleri | Düşük | Kod bölümleri | Fonksiyonlar, metodlar | Geliştirme süreci boyunca |
| Sistem Testleri | Yüksek | Sistem bütünlüğü | End-to-end iş akışları | Tüm entegrasyonlardan sonra |
| Kabul Testleri | Yüksek | Müşteri beklentileri | Gerçek kullanım senaryoları | Release öncesi / UAT |

## 

---

# **BÖLÜM 2: ÇAĞDAŞ TEST YAKLAŞIMLARI**

## **2.1 Agile ve DevOps Ortamlarında Test**

<<<<<<< HEAD
Agile metodolojisi, yazılım geliştirme sürecini iteratif ve hızlı teslimat odaklı hâle getirmiştir. Bu dönüşüm, test uzmanının rolünü klasik “sprint sonunda test eden kişi” modelinden çıkarıp, sürecin başından itibaren kaliteyi sahiplenen bir rol hâline getirmiştir.

**1. Agile’da Test Uzmanının Rolü**

Agile ekiplerde testçi:

- Sprint planning’e katılır.
- User story’leri daha yazılırken inceler.
- Acceptance Criteria’ların netliğini sorgular.
- Edge case’leri erken aşamada ortaya çıkarır.
- Geliştirici ile paralel çalışır.

Örneğin:

User Story: “Kullanıcı kredi kartı ile ödeme yapabilmelidir.”

Test uzmanı burada şunları sorar:

- 3D Secure zorunlu mu?
- Yabancı kart senaryosu var mı?
- Limit aşımı nasıl ele alınır?
- Timeout durumunda sistem nasıl davranır?
- Aynı ödeme isteği iki kez gönderilirse ne olur? (idempotency)

**2. Shift-Left Testing Yaklaşımı**

DevOps kültüründe test süreci “sona bırakılan” bir adım değildir.

Shift-left yaklaşımı:

- Test senaryolarının tasarım aşamasında yazılması
- API contract’larının erken doğrulanması
- Mock servislerle erken entegrasyon testi
- Unit test coverage takibi

Örnek:

Backend ekibi bir OrderService geliştiriyor.

Testçi:

- Swagger dokümanını inceler
- Status code senaryolarını çıkarır (200, 400, 401, 500)
- Negatif senaryoları netleştirir
- Boundary value analizi uygular

Kod production’a çıkmadan riskler minimize edilir.

**3. CI/CD Hatlarında Testin Konumu**

DevOps ortamında testler manuel tetiklenen aktiviteler değil, pipeline’ın parçasıdır.

Tipik bir CI/CD akışı:

- Developer PR açar
- Pipeline tetiklenir
- Unit testler çalışır
- Static code analysis yapılır
- API testleri koşar
- UI smoke testleri çalışır
- Build deploy edilir

Eğer herhangi bir test fail olursa:

- Merge engellenir
- Release bloke olur

Burada test uzmanının görevi sadece test yazmak değildir. Aynı zamanda:

- Hangi testler PR aşamasında koşmalı?
- Hangi testler nightly çalışmalı?
- Hangi testler release öncesi koşmalı?

bunların stratejisini belirlemektir.

**4. Test Piramidi ve Strateji**

DevOps ortamında her şeyi UI’dan test etmeye kalkarsan pipeline çöker.

Sağlıklı dağılım:

- %60–70 Unit Test
- %20–30 API/Service Test
- %5–10 UI Test

Örnek:

Bir ödeme sisteminde:

- Komisyon hesaplama → Unit test
- Ödeme oluşturma API’si → API test
- “Ödeme başarılı” ekranı → UI smoke

Her şey UI’dan test edilirse:

- Süre uzar
- Flaky test artar
- Güven azalır

**5. Hız ve Kalite Dengesi**

DevOps ortamında en büyük hata şudur:

“Hızlı çıkalım, sonra düzeltiriz.”

Gerçek yaklaşım şu olmalı:

- Kritik path için otomasyon zorunlu
- Regression suite nightly çalışmalı
- Smoke testler her deploy’da koşmalı
- Prod ortamı monitoring ile desteklenmeli

Prod ortamı monitoring ile desteklenmeli; teknik metrikler (error rate, latency v.b) ve iş metrikleri (başarılı işlem oranı v.b) izlenmeli, anomali durumlarında otomatik alarm mekanizması devreye girmelidir.

Örneğin:

E-ticaret sisteminde checkout flow kırıldıysa:

- Bu, smoke testle anında yakalanmalı
- Kullanıcı rapor etmeden önce pipeline bunu durdurmalı

**6. Agile + DevOps Ortamında Testçinin Evrimi**

Modern test uzmanı:

- Sadece bug bulan kişi değildir
- Risk analisti gibi düşünür
- Süreç tasarımına katkı sağlar
- Otomasyon stratejisi kurar
- Monitoring (İzleme) ve observability (Gözlemlenebilirlik) kavramlarını bilir
- Async job ve queue davranışlarını test eder

Monitoring: Sistemin sağlık durumunu önceden belirlenmiş metrikler (error rate, response time, CPU vb.) üzerinden sürekli izleme ve eşik değer aşıldığında alarm üretme sürecidir

Observability: Bir sistemde sorun oluştuğunda, log, metric ve trace verilerini kullanarak problemin nedenini derinlemesine analiz edebilme ve “neden oldu?” sorusuna cevap verebilme yeteneğidir

Örneğin:

Queue kullanan sistemlerde:

- Duplicate işlem test edilir
- Retry mekanizması test edilir
- Eventual consistency (Zamanla sağlanan tutarlılık) senaryoları doğrulanır

Retry mekanizması : Geçici hata durumunda sistemin işlemi tekrar deneme davranışı doğru çalışıyor mu, kontrol edilir

Eventual consistency senaryoları doğrulanır; dağıtık sistemlerde işlemin sonucunun anlık değil, belirli bir süre sonunda tüm bileşenlerde tutarlı hâle gelip gelmediği test edilir

**7. Gerçek Hayat Örneği**

Bir fintech uygulamasında:

- PR açıldığında 4 dakikalık smoke suite koşuyor
- Nightly 45 dakikalık regression suite var
- Haftalık full E2E koşuyor
- Production’da health check endpoint’leri izleniyor

Bu yapı sayesinde:

- Kritik bug’lar merge olmadan yakalanıyor
- Uzun regression sprint içinde blokaj yaratmıyor
- Release günü sürpriz yaşanmıyor
=======
Agile metodolojisi, yazılım geliştirme sürecini hızlandırmış ve test uzmanının rolünü önemli ölçüde dönüştürmüştür. DevOps çerçevesinde test ve geliştirme süreçleri entegre edilmiş, kısıtlı zaman dilimlerinde kaliteyi sürdürülebilir şekilde sağlamak gerekli hâle gelmiştir. CI/CD hatlarında testler otomatikleştirilir, her sprint sürecinde düzenli olarak çalıştırılır ve hızlı geri bildirim sağlanır.
>>>>>>> 86751f4 (chore: small adjustments)

---

## **2.2 Test Piramidi Konsepti**

Test piramidi, etkili bir test stratejisinin yapısını tanımlar. Bu modele göre testler üç ana seviyede ele alınır:

* **Temel Seviye:** Birim testleri (çok sayıda, hızlı çalışan testler)

* **Orta Seviye:** Entegrasyon testleri (orta sayıda, sistem bileşenleri arasındaki etkileşimi doğrulayan testler)

* **Tepe Seviye:** Uçtan uca (End-to-End) testler (az sayıda, ancak daha yavaş ve kapsamlı testler)

Bu yapı, testlerin büyük çoğunluğunun düşük seviyelerde gerçekleştirilmesi gerektiği ilkesine dayanır.

---

## **2.3 Risk Tabanlı Test**

Risk tabanlı test yaklaşımı, test kaynaklarının en yüksek riskin bulunduğu alanlara odaklanmasını sağlar. Kritik işlevler daha yoğun test edilirken, sık değişen veya iş etkisi yüksek olan alanlar önceliklendirilir. Bu sayede sınırlı zaman ve kaynaklarla maksimum kalite sağlanması hedeflenir.

**BÖLÜM 3: TEST OTOMASYONU VE ARAÇLAR**

---

## **3.1 Modern Test Otomasyonu**

Test otomasyonu, yazılım test süreçlerinde **hız ve verimliliği artırırken**, uzun vadede **maliyeti düşürmeyi** hedefler. Tekrarlayan testlerin otomatikleştirilmesi sayesinde insan hataları azalır ve daha hızlı geri bildirim sağlanır.

Günümüzde yaygın olarak kullanılan otomasyon araçları şunlardır:

* **Selenium:** Web uygulamalarının tarayıcı bazlı otomasyonu

* **Cypress:** Hızlı, güvenilir ve modern web uygulama testleri

* **Appium:** Android ve iOS mobil uygulama testleri

* **JUnit / TestNG:** Java tabanlı birim ve entegrasyon testleri

* **pytest:** Python tabanlı birim ve API testleri

* **Postman:** API testleri ve koleksiyon bazlı otomasyon

Bu araçlar, projenin teknolojik yapısına ve test ihtiyaçlarına göre seçilmelidir.

---

## **3.2 Java ile Test Yazma (API Testi Örneği)**

Aşağıda **Java \+ Rest Assured \+ JUnit 5** kullanılarak yazılmış örnek bir API testi yer almaktadır.

| import org.junit.jupiter.api.Test; import static org.junit.jupiter.api.Assertions.\*; import static io.restassured.RestAssured.\*; import io.restassured.response.Response; public class APITestExample {     @Test     public void testAPIResponse() {         Response response \= given()                 .baseUri("https://api.example.com")                 .basePath("/users")                 .when()                 .get()                 .then()                 .statusCode(200)                 .extract()                 .response();         assertTrue(response.jsonPath().getInt("\[0\].id") \> 0); } } |
| :---- |

**Açıklama:**

* API’ye GET isteği gönderilir

* HTTP status code’un **200** olduğu doğrulanır

* Dönen response içindeki ilk kullanıcının `id` alanının varlığı ve geçerliliği kontrol edilir

## **3.3 JavaScript ile Test Yazma (Cypress Örneği)**

Aşağıda **Cypress** kullanılarak yazılmış örnek bir kullanıcı giriş (login) testi yer almaktadır.

| describe('Login Test', () \=\> {   it('Kullanıcı başarıyla giriş yapabilir', () \=\> {     cy.visit('https://example.com/login')     cy.get('input\[name="email"\]').type('test@example.com')     cy.get('input\[name="password"\]').type('password123')     cy.get('button\[type="submit"\]').click()     cy.url().should('include', '/dashboard')  }) }) |
| :---- |

**BÖLÜM 4: BUG RAPORLAMA VE YÖNETİMİ**

**4.1 Etkili Hata Raporu**

Bir etkili hata raporu şunları içermelidir:

* Başlık (sorunu açıkça tanımlayan kısa bir açıklama),   
* Açıklama (ayrıntılı problem),   
* Adımlar (hatayı yeniden üretmek için talimatlar),   
* Beklenen Sonuç,   
* Gerçekleşen Sonuç,   
* Ortam (işletim sistemi, tarayıcı, sürüm numaraları),  
* Ek Dosyalar (ekran görüntüleri, log dosyaları).

**4.2 Hata Yaşam Döngüsü**

### 1\. Açık (Open / New)

* Hata bulunur ve testçi/destek ekibi tarafından **raporlanır**.

* Hâlâ kimseye atanmadı, sadece sistemde kayıtlı.

---

* Hata ilgili geliştiriciye ya da teknik birime **atanır.**

* Artık çözümden sorumlu biri bellidir.

---

### 3\. İncelemede (In Progress / In Review / Testing)

* Geliştirici hatayı çözmek için çalışıyordur veya çözmüş ve test ediliyordur.

* QA/test uzmanı da kontrol ediyor olabilir.

---

### 4\. Kapatıldı (Closed / Resolved)

* Hata **düzeltilmiş ve testten başarıyla geçmiş** demektir.

* Sistemde kapatılır. Artık bir problem olarak görülmez.

---

### 5\. Yeniden Açıldı (Reopened)

* Düzeltme **başarısız olmuş**, hata hâlâ devam ediyordur.

* Ya da düzeltme başka bir yeri bozmuştur.

* Bu durumda hata yeniden aktif olur ve süreç başa döner.

**BÖLÜM 5: PERFORMANS VE YÜKLEME TESTLERİ**

## 5.1 Performans Testi Nedir?

**Performans testi**, bir yazılım sisteminin **yük altında nasıl davrandığını** analiz etmek için yapılan testtir. Amaç:

* Yanıt süresini ölçmek (ne kadar hızlı?)

* Sistem kapasitesini belirlemek (kaç kullanıcıya kadar dayanır?)

* Stabiliteyi test etmek (uzun süreli yükte çöker mi?)

Bu testler sayesinde sistemin zayıf noktaları, darboğazları ve olası çökme senaryoları önceden tespit edilir.

---

### **🔧 Popüler Performans Test Araçları**

| Araç | Açıklama |
| ----- | ----- |
| **JMeter** | Açık kaynak, API ve web yük testi için yaygın kullanılır. GUI’si vardır. |
| **LoadRunner** | Kurumsal düzeyde güçlü, pahalı ve gelişmiş analiz yetenekleri sunar. |
| **Gatling** | Scala tabanlı, senaryoları kodla tanımlarsın, CI/CD entegrasyonu iyidir. |
| **k6** | JavaScript tabanlı, modern ve geliştirici dostu CLI odaklı araçtır. |

---

## **🎯 5.2 Performans Testi Hedefleri**

Performans testi rastgele yapılmaz. **Ölçülebilir ve net hedefler** belirlenir:

| Hedef | Açıklama |
| ----- | ----- |
| **Ortalama Yanıt Süresi \< 500ms** | Kullanıcıların genel deneyimi akıcı olmalı. 500ms sınır olarak kabul edilir. |
| **P95 Yanıt Süresi \< 1000ms** | En yavaş %5’lik istek bile 1 saniyeyi geçmemeli. Kritik bir metrik. |
| **Hata Oranı \< %1** | 1000 istekte en fazla 10’u hata verebilir. Daha fazlası kabul edilemez. |
| **Kapasite: 1000 Eş Zamanlı Kullanıcı** | Sistem bu kadar kullanıcıyı aynı anda kaldırmalı. Test bu sınırı doğrular. |

---

### **📌 Notlar:**

* **P95 (95. percentile):** %95’lik isteklerin şu sürede tamamlanması gerek gibi okunur. Ortalama yanıltıcı olabilir, P95 gerçek yükü gösterir.

* Yük testi (load), stres testi (stress), dayanıklılık testi (soak) gibi farklı test türleri de bu başlık altında yer alır.

* Testlerin etkili olması için **gerçek kullanım senaryolarını modellemek** önemlidir.

**BÖLÜM 6: GÜVENLİK TESTİ**

6.1 Yazılım Güvenliğinin Temelleri

Güvenlik testi, yazılımdaki zafiyetleri ve tehditleri belirler. SQL Enjeksiyonu, Cross-Site Scripting (XSS), CSRF Saldırıları, Yetkilendirme sorunları, Şifreleme zayıflıkları bunlardan bazılarıdır.

6.2 OWASP Top 10

* Kırılan Erişim Kontrolü  
* Şifreleme Hatası  
* Enjeksiyon  
* Güvensiz Tasarım  
* Yanlış Yapılandırma  
* Tehlikeli ve Eski Bileşenler  
* Kimlik Doğrulama Hatası  
* Veri Bütünlüğü Başarısızlıkları  
* Günlüğe Kaydetme Hatası  
* Server Tarafı İstek Sahteciliği  
* Güvenlik Test Araçları


**BÖLÜM 7: MOBİL UYGULAMA TESTİ**  
7.1 Mobil Test Zorlukları

Çok sayıda cihaz ve işletim sistemi, Farklı ekran boyutları, Ağ koşulları, Pil tüketimi, Sensörler ve konum hizmetleri.

7.2 Mobil Test Araçları

\- Appium: iOS ve Android cihazlarda hem native hem de hybrid mobil uygulamaların otomasyon testini yapabilen açık kaynak framework. WebDriver protokolünü kullanarak çapraz platform testi sağlar.

\- Espresso: Android native uygulamalar için geliştirilmiş güçlü bir test framework. Daha hızlı ve stabil testler yazmak için kullanılan, cihaz etkileşimi üzerine odaklanan bir araç.

\- XCTest: Apple tarafından geliştirilen iOS native uygulamaları test etmek için resmi framework. Swift ve Objective-C ile yazılmış uygulamalara ait UI ve unit testleri oluşturmaya olanak tanır.

\- TestFlight: Apple’ın iOS uygulamalarının beta test dağıtımı için sunduğu resmi platformu. Uygulamaları tester gruplara göndererek kullanıcılardan gerçek ortamda geri bildirim almayı sağlar.

\- Firebase Test Lab: Google’ın bulut tabanlı test altyapısı. Fiziksel cihazlara ve emülatörlere erişerek otomatik ve manuel testleri ölçeklenebilir şekilde çalıştırmayı mümkün kılar.

**BÖLÜM 8: API TESTİ**  
---

## **8.1 API Test Prensipleri**

API testleri, uygulamanın arka uç servislerinin doğruluğunu, güvenliğini ve performansını doğrulamayı amaçlar. UI’dan bağımsız olduğu için daha hızlı geri bildirim sağlar ve sistemin çekirdeğini test eder.

---

### **8.1.1 HTTP Durum Kodları ve Anlamları**

API testlerinde en sık kullanılan HTTP durum kodları şunlardır:

* **200 (OK):** İstek başarıyla gerçekleştirilmiştir ve sunucu istenen kaynağı döndürmüştür.

* **201 (Created):** Yeni bir kaynak başarıyla oluşturulmuştur.

* **204 (No Content):** İstek başarılıdır ancak response body içeriği yoktur.

* **400 (Bad Request):** İstek hatalı veya eksik parametreler içerdiği için sunucu tarafından işlenmemiştir.

* **401 (Unauthorized):** Kimlik doğrulama yapılmamıştır veya geçersizdir.

* **403 (Forbidden):** Kimlik doğrulama yapılmış olsa bile erişim yetkisi yoktur.

* **404 (Not Found):** İstenen kaynak sunucuda bulunamamıştır.

* **500 (Internal Server Error):** Sunucu tarafında beklenmeyen bir hata oluşmuştur.

* **502 (Bad Gateway):** Sunucu, ara sunucudan geçersiz bir yanıt almıştır.

* **503 (Service Unavailable):** Servis geçici olarak kullanılamaz durumdadır (bakım, yoğunluk vb.).  
---

### **8.1.2 API Test Süreci**

API testleri genellikle aşağıdaki adımlar izlenerek gerçekleştirilir:

1. **Test ortamını hazırlayın:**  
    Test edilecek API endpoint’leri, kimlik doğrulama yöntemi (API Key, OAuth vb.)  ve test verileri belirlenir.

2. **Request oluşturun:**  
    HTTP methodu (GET, POST, PUT, DELETE), header’lar, query parametreleri ve request body yapılandırılır.

3. **Request gönderin:**  
    Hazırlanan istek API’ye gönderilir ve response alınır.

4. **Response doğrulayın:**  
    HTTP durum kodu, response body formatı (JSON/XML) ve beklenen alanlar kontrol edilir.

5. **Hata senaryolarını test edin:**  
    Geçersiz veri, yetkisiz erişim, bulunamayan kaynak gibi negatif senaryolar doğrulanır.

6. **Performans testleri yapın:**  
    Yanıt süresi, timeout davranışı ve eş zamanlı istekler değerlendirilir.

7. **Test sonuçlarını raporlayın:**  
    Başarılı ve başarısız testler dokümante edilir.

---

### **8.1.3 API Test Araçları**

### Yaygın olarak kullanılan API test araçları şunlardır:

* **Postman:** GUI tabanlı, request oluşturma, otomatik test yazma ve koleksiyon yönetimi sağlar.

* **Thunder Client (VS Code):** Hafif ve hızlı, VS Code içine entegre çalışan API test aracıdır.

* **REST Client (VS Code):** `.rest` dosyaları üzerinden API testleri yapmayı sağlar.

* **cURL:** Komut satırı üzerinden HTTP istekleri göndermek için kullanılan güçlü bir araçtır.

* **Insomnia:** Modern arayüzlü, Postman benzeri API test editörüdür.

* **SoapUI:** SOAP ve REST API’ler için profesyonel test imkânı sunar.

### **8.1.4 Request ve Response Örnekleri**  **GET İsteği Örneği**  

| GET /api/users/1 HTTP/1.1 Host: api.example.com Authorization: Bearer token123 Response (200 OK):{"id": 1,"name": "Ahmet Yılmaz", "email": "aaa[@example.com](mailto:ahmet@example.com)"} |
| :---- |

#### 

# **BÖLÜM 9: KEŞİF TESTİ (EXPLORATORY TESTING)**

## 9.1 Keşif Testi Nedir?

Keşif testi, önceden detaylı test senaryoları yazılmadan gerçekleştirilen, test uzmanının aynı anda **öğrenme, test etme ve analiz yapma** faaliyetlerini yürüttüğü bir test yaklaşımıdır. Amaç, beklenmeyen davranışları ve gizli riskleri ortaya çıkarmaktır.

Keşif testi:

* Belirsiz gereksinimlerde

* Yeni geliştirilen özelliklerde

* Karmaşık iş akışlarında

yüksek katma değer sağlar.

##      9.2 Keşif Test Teknikleri

* ### Sınır Değer Analizi (Boundary Value Analysis) : 

Giriş alanlarının **alt ve üst sınırlarını** test etmeye odaklanır.

Çünkü hatalar genelde sınırda çıkar.  
 **Örnek:** 1–100 arası geçerliyse → 0, 1, 100, 101 test edilir.

---

* ### Eşdeğerlik Bölümlendirmesi (Equivalence Partitioning)

Girişleri **geçerli/geçersiz gruplara ayırıp**, her gruptan **bir örnek** test edilir.

Aynı davranışı gösterecek girdiler bir araya toplanır.  
 **Örnek:** Yaş 18–65 arası geçerliyse → 25 test etmek yeterlidir (bu aralık için).

---

* ### Durum Geçiş Testi (State Transition Testing)

Sistemin **farklı durumlar** ve **geçişlerini** test eder.

"Şifreni 3 kere yanlış girince hesap kilitlenir" gibi davranışlar burada test edilir.  
 **Örnek:** Giriş denemesi → Başarısız → Başarısız → Başarısız → Kilitli

---

* ### Neden–Sonuç Analizi (Cause–Effect Graphing)

**Girdiler (neden)** ve **çıktılar (sonuç)** arasındaki mantıksal ilişkiyi analiz eder.

Karar tablosu oluşturarak karmaşık koşulları sadeleştirir.  
 **Örnek:**

* Neden: Checkbox seçildi **VE** parola girildi

* Sonuç: Giriş butonu aktif olur

---

* ### Hata Tahminine Dayalı Test (Error Guessing)

Test uzmanının **tecrübesine dayalı sezgisel tahmin** yöntemidir.

“Bu kısım patlamaya müsait” diyorsan test yazarsın.  
 **Örnek:** Alan boş bırakılırsa sistem çöker mi? Emoji girilirse ne olur?

---

# **BÖLÜM 10: YAPAY ZEKA VE MAKİNE ÖĞRENMESİ DESTEKLİ TESTLER**  10.1 Yapay Zeka ve Test Otomasyonu

Yapay zeka, test otomasyonuna adaptif ve öğrenebilir bir yapı kazandırır. Geleneksel otomasyon testleri sabit selektörlere dayanırken, AI tabanlı testler UI değişikliklerine uyum sağlayabilir.

Kullanım alanları:

* Görsel regresyon testleri

* Akıllı hata tahmini

* Otomatik test verisi üretimi

* Test bakım maliyetinin azaltılması

  ## 

## 10.2 Popüler AI Destekli Test Araçları

### **Applitools**

Applitools, yapay zeka destekli **görsel regresyon testi** aracıdır. Uygulamanın UI görünümünü insan gözüne benzer bir şekilde analiz ederek, yalnızca **anlamlı görsel değişiklikleri** raporlar. CSS, layout ve responsive tasarım kaynaklı hataların erken tespitinde etkilidir.

**Mabl**

Mabl, web uygulamaları için geliştirilmiş **akıllı uçtan uca (end-to-end) test otomasyon platformudur**. Yapay zeka sayesinde test senaryoları UI değişikliklerine uyum sağlayabilir ve bakım maliyetini azaltır. CI/CD pipeline’larıyla entegre çalışır.

### **Testim.io**

Testim.io, AI destekli **otomatik selector yönetimi** ve hızlı test geliştirme yetenekleri sunan bir test otomasyon aracıdır. UI değişikliklerinde testlerin kırılmasını minimize ederek, flaky test ( sonuçları tutarsız testler ) problemini azaltmayı hedefler.

### **Sauce Labs**

* Sauce Labs, bulut tabanlı test altyapısı sunan ve yapay zeka destekli analizlerle **test sonuçlarını ve hata eğilimlerini** değerlendiren bir platformdur. Çoklu tarayıcı ve gerçek cihaz desteği ile ölçeklenebilir testler yapılmasını sağlar.


## 10.3 AI Tabanlı Test Otomasyonunun Faydaları

* Selektör değişikliklerine otomatik uyum

* Daha az flaky test

* Daha hızlı test geliştirme

* Akıllı bekleme mekanizmaları

## 10.4 Görsel Regresyon Testi

Görsel regresyon testi, uygulamanın UI görünümünde oluşan istenmeyen değişiklikleri piksel seviyesinde tespit eder.

İş akışı:

1. Referans (baseline) görüntü alınır

2. Test çalıştırılır

3. Görüntüler karşılaştırılır

4. Farklılıklar raporlanır

## 10.5 Tahmini Analitik ile Test Planlama

Makine öğrenmesi, geçmiş test verilerini analiz ederek:

* Riskli modülleri

* Başarısız olma ihtimali yüksek testleri

* Test kapsamı optimizasyonunu

belirleyebilir.

## 10.6 NLP ile Test Yazma (BDD Yaklaşımı)

Doğal Dil İşleme (NLP), test senaryolarının insan dilinde yazılıp otomatik teste dönüştürülmesini sağlar.

Örnek:

Feature: Kullanıcı Girişi  
Scenario: Başarılı giriş  
Given Kullanıcı login sayfasında  
When Geçerli e-posta ve şifre girer  
Then Dashboard sayfasına yönlendirilir

## 10.7 Machine Learning ile Test Veri Üretimi

Machine Learning (ML) algoritmaları, test süreçlerinde kullanılmak üzere **gerçekçi, tutarlı ve çeşitli test verilerinin otomatik olarak üretilmesini** sağlar. Rastgele (random) veri üretimi yerine, **gerçek kullanıcı davranışlarını ve sistem kullanım desenlerini taklit eden** veri setleri oluşturulabilir.

Bu yaklaşım, özellikle büyük veriyle çalışan sistemlerde ve karmaşık iş kurallarına sahip uygulamalarda test kalitesini ciddi biçimde artırır.

### **Avantajları**

* **Daha gerçekçi test senaryoları:**  
   Üretilen veriler, gerçek kullanıcı davranışlarına daha yakın olduğu için test sonuçları daha anlamlı olur.

* **Sınır durumlarının (edge cases) otomatik tespiti:**  
   ML modelleri, nadir görülen ancak kritik hatalara yol açabilecek veri kombinasyonlarını otomatik olarak keşfedebilir.

* **Veri gizliliği yasalarına uyum:**  
   Gerçek müşteri verileri kullanılmadan, KVKK ve GDPR gibi regülasyonlara uygun **sentetik test verileri** üretilebilir.

* **Performans ve yük testleri için yüksek hacimli veri üretimi:**  
   Büyük ölçekli testler için kısa sürede milyonlarca kayıt üretilebilir ve sistemin dayanıklılığı ölçülebilir.

---

### **Java ile ML Destekli Test Veri Üretimi – Basit Örnek**

Aşağıdaki örnek, **Java** kullanılarak:

* Gerçekçi kullanıcı verisi üretmeyi

* Edge-case içeren veri setleri oluşturmayı  
  amaçlayan **pratik bir yaklaşımı** göstermektedir.

Bu örnekte:

* `Java Faker` ile temel veri üretilir  
* Basit bir kural tabanlı “öğrenme” yaklaşımıyla sınır durumları eklenir

| import com.github.javafaker.Faker; import java.util.ArrayList; import java.util.List; import java.util.Random; public class MLBasedTestDataGenerator {     private static final Faker faker \= new Faker();     private static final Random random \= new Random();     public static void main(String\[\] args) {         List\<User\> users \= generateUsers(1000);         users.forEach(System.out::println);     }     public static List\<User\> generateUsers(int count) {         List\<User\> users \= new ArrayList\<\>();         for (int i \= 0; i \< count; i++) {             User user \= new User();             user.setName(faker.name().fullName());             user.setEmail(faker.internet().emailAddress());             // ML benzeri yaklaşım: edge-case üretme olasılığı             int age;             if (random.nextDouble() \< 0.1) { // %10 edge-case                 age \= random.nextBoolean() ? 0 : 120;             } else {                 age \= faker.number().numberBetween(18, 65);             }             user.setAge(age);             users.add(user);         }         return users;     } } class User {     private String name;     private String email;     private int age;     public void setName(String name) { this.name \= name; }     public void setEmail(String email) { this.email \= email; }     public void setAge(int age) { this.age \= age; }     @Override     public String toString() {         return name \+ " | " \+ email \+ " | age=" \+ age;     } } |
| :---- |

### **Bu yaklaşım neyi temsil eder?**

* Gerçek sistemlerden öğrenilen dağılımlara göre veri üretme

* Sık görülen \+ nadir (edge) senaryoları birlikte test etme

* Performans, validasyon ve güvenlik testlerinde **yüksek değerli veri setleri** oluşturma

📌 Gerçek ML entegrasyonlarında:

* Geçmiş prod verileri (anonimleştirilmiş)

* Basit clustering veya regression modelleri

* Feature bazlı risk skorlamaları  
  kullanılarak bu yapı daha ileri seviyeye taşınabilir.

## 10.8 Anomali Tespiti (Anomaly Detection)

Anomali tespiti, sistemin **normal davranış kalıplarından sapmaları** otomatik olarak algılamayı amaçlayan yapay zeka destekli bir yaklaşımdır. AI modelleri, geçmiş metrikleri analiz ederek “normal” davranışı öğrenir ve olağan dışı durumları gerçek zamanlı olarak tespit eder.Örneğin, bir API’nin ortalama yanıt süresi 200 ms civarındayken aniden 2000 ms seviyesine çıkarsa, sistem bu durumu **anomali** olarak işaretler ve otomatik olarak alarm üretir.

### **Anomali Tespiti Senaryoları**

* **Performans Bozulması:**  
   Yanıt sürelerinin normal eşik değerlerin üzerine çıkması

* **Hata Oranı Artışı:**  
   Test başarısızlık oranlarının geçmiş ortalamaların üzerine çıkması

* **Bellek Kaçağı (Memory Leak):**  
   Bellek kullanımının zamanla sürekli artması ve serbest bırakılmaması

* **İstisnai Davranışlar:**  
   Beklenmeyen exception’ların veya sistem crash’lerinin ortaya çıkması

Anomali tespiti özellikle **CI/CD pipeline’larında**, performans testlerinde ve canlı sistem izleme süreçlerinde yüksek değer sağlar.

---

## 10.9 Pratik Uygulama: Applitools ile Görsel Regresyon Testi (Java)

Applitools, yapay zeka destekli bir **görsel regresyon test platformudur**. Klasik piksel karşılaştırması yerine, insan gözüne göre “anlamlı” farkları tespit eden bir algoritma kullanır.

Aşağıda **Java \+ Selenium \+ Applitools Eyes** kullanılarak hazırlanmış **temiz ve çalışabilir** bir örnek yer almaktadır.

### **Örnek: Login Sayfası Görsel Regresyon Testi**

| import com.applitools.eyes.selenium.Eyes; import org.junit.jupiter.api.Test; import org.openqa.selenium.By; import org.openqa.selenium.WebDriver; import org.openqa.selenium.chrome.ChromeDriver; public class ApplitoolsVisualTest {     @Test     public void testLoginPageVisualRegression() {         WebDriver driver \= new ChromeDriver();         Eyes eyes \= new Eyes();         try {             // Applitools API Key             eyes.setApiKey("APPLITOOLS\_API\_KEY");             // Test başlat             eyes.open(driver, "MyApp", "Login Page Visual Test");             // Sayfaya git             driver.get("https://example.com/login");             // Tüm sayfayı kontrol et             eyes.checkWindow("Login Page \- Full Page");             // Belirli bir alanı kontrol et             driver.findElement(By.name("email")).click();             eyes.checkRegion(By.name("email"), "Email Input Field");             // Testi kapat             eyes.close();         } finally {             driver.quit();             eyes.abortIfNotClosed();         }     } } |
| :---- |

### **Bu test neyi sağlar?**

* UI değişikliklerinin otomatik tespiti

* CSS veya layout kaynaklı hataların erken yakalanması

* Flaky UI testlerinin azaltılması

**Layout**, bir sayfadaki öğelerin **konumu, hizalanması, boyutu ve birbirleriyle olan ilişkisini** ifade eder.

Layout kaynaklı problemler, **işlev doğru çalışsa bile** arayüzün **görsel veya kullanılabilirlik açısından bozulmasıdır**.

Yani:

Backend sağlam, buton çalışıyor…  
Ama kullanıcı **butonu göremiyor / tıklayamıyor**.

**En sık görülen layout kaynaklı problemler**

### **1️⃣ Responsive kırılmalar**

### Masaüstünde düzgün ; 

Mobil veya tablet görünümünde : “ Buton ekrandan taşıyor , Metinler üst üste biniyor , Menü yarım görünüyor “

## **10\. AI Tabanlı Test Otomasyonunun Sınırlamaları ve Dikkat Edilmesi Gerekenler**

Yapay zeka destekli test çözümleri güçlü olmakla birlikte **her problem için uygun değildir**. Yanlış kullanım durumunda maliyet ve karmaşıklık yaratabilir.

### **Başlıca Sınırlamalar**

* **Veri Gereksinimi:**  
   Etkili AI modelleri, anlamlı sonuçlar üretmek için yüksek miktarda kaliteli veriye ihtiyaç duyar.

* **Başlangıç Maliyeti:**  
   AI tabanlı test araçları lisans ve entegrasyon maliyeti açısından pahalı olabilir.

* **Şeffaflık Sorunu (Black-Box Problemi):**  
   AI’nın neden belirli bir kararı verdiğini açıklamak zor olabilir.

* **Eğitim ve Adaptasyon Süresi:**  
   Modellerin öğrenmesi ve sistemle uyumlu hale gelmesi zaman alır.

* **False Positive Riski:**  
   Gerçek bir problem olmayan durumlar hatalı şekilde anomali olarak işaretlenebilir.

### **Sonuç**

Yapay zeka ve makine öğrenmesi, test otomasyonunu dönüştürmektedir. Ancak bu teknolojiler **doğru problem–doğru araç** eşleşmesiyle kullanıldığında anlamlıdır. Deneyim, mühendislik sezgisi ve sağduyu olmadan AI tek başına kaliteyi garanti etmez.

# **BÖLÜM 11: TEST RAPORLAMA VE İSTATİSTİKLER**

## **11.1 Test Metrikleri**

Test metrikleri, test sürecinin etkinliğini ölçmek ve karar alma süreçlerini desteklemek için kullanılır.

* **Test Geçiş Oranı (Test Pass Rate):**  
   (Geçen Test Sayısı / Toplam Test Sayısı) × 100

* **Hata Yoğunluğu (Defect Density):**  
   Bulunan Hata Sayısı / Test Edilen Kod veya Fonksiyon Sayısı

* **Test Kapsamı (Test Coverage):**  
   Test Edilen Kod / Toplam Kod × 100

Bu metrikler, kalite trendlerini izlemek ve riskli alanları belirlemek için düzenli olarak analiz edilmelidir.
---

## **11.2 Etkili Test Raporu**

Etkili bir test raporu, teknik ekipler kadar iş paydaşları tarafından da anlaşılabilir olmalıdır.

Bir test raporu aşağıdaki bilgileri içermelidir:

* Test edilen sistem ve sürüm bilgileri

* Test tarihleri ve testten sorumlu kişiler

* Çalıştırılan test sayısı ve sonuçları

* Bulunan defektler (önem ve öncelik seviyeleriyle)

* Riskler ve iyileştirme önerileri

* Ekler (log dosyaları, ekran görüntüleri, rapor çıktıları)

---

## **11.3 Dashboard ve Görselleştirme Araçları**

Test sonuçlarının görselleştirilmesi, karar alma sürecini hızlandırır.

Yaygın araçlar:

* **Jira:** Hata takibi ve raporlama  
* **TestRail:** Test senaryosu ve raporlama yönetimi  
* **Zephyr:** Jira entegrasyonlu test yönetimi  
* **Allure:** Otomatik testler için görsel ve detaylı raporlar

---

# **BÖLÜM 12: SÜREKLİ ENTEGRASYON VE DAĞITIM (CI/CD)**

## **12.1 CI/CD Nedir?**

* **Sürekli Entegrasyon (CI):**  
   Kod değişikliklerinin sık aralıklarla merkezi repository’ye entegre edilmesi ve otomatik testlerin çalıştırılması sürecidir.

* **Sürekli Dağıtım (CD):**  
   Testlerden başarıyla geçen kodların otomatik olarak staging ve production ortamlarına aktarılmasıdır.

CI/CD, hataların erken yakalanmasını ve daha güvenilir sürümler yayınlanmasını sağlar.

---

## **12.2 CI/CD Pipeline’da Test Süreci**

Tipik bir CI/CD test akışı şu şekildedir:

1. Geliştirici kodu repository’ye gönderir

2. Birim testleri otomatik olarak çalışır

3. Entegrasyon testleri tetiklenir

4. Code coverage kontrol edilir

5. Performans testleri çalıştırılır

6. Güvenlik taramaları yapılır

7. Hata yoksa staging ortamına dağıtım yapılır

8. UAT testlerinden sonra production’a dağıtım gerçekleştirilir

---

## **12.3 Popüler CI/CD Araçları**

* Jenkins

* GitLab CI/CD

* GitHub Actions

* CircleCI

* Azure DevOps

---

# **BÖLÜM 13: BULUT TABANLI TEST**

## **13.1 Bulut Testlemenin Avantajları**

Bulut tabanlı test çözümleri, geleneksel test altyapılarına kıyasla önemli avantajlar sağlar:

* Ölçeklenebilir kaynak kullanımı

* Çok sayıda cihaz ve işletim sistemi üzerinde test imkânı

* Farklı coğrafyalardan test edebilme

* Altyapı maliyetlerinin düşmesi

---

## **13.2 Bulut Test Platformları**

Yaygın kullanılan bulut test platformları:

* **BrowserStack:** Web ve mobil uygulamalar için gerçek cihaz testleri  
* **Sauce Labs:** Otomasyon ve gerçek cihaz desteği  
* **AWS Device Farm:** AWS entegrasyonlu mobil ve web testleri  
* **LambdaTest:** Bulut tabanlı Selenium testleri

---

# **BÖLÜM 14: KARİYER VE PROFESYONEL GELİŞİM**

## **14.1 Gerekli Beceriler**

**Teknik Beceriler:**

* Java ve temel programlama bilgisi

* Test otomasyon framework’leri

* API ve entegrasyon testleri

* SQL ve veri tabanı bilgisi

* Güvenlik testlerinin temelleri

**Yumuşak Beceriler:**

* Etkili iletişim

* Takım çalışması

* Problem çözme yeteneği

* Eleştirel düşünme

* Zaman yönetimi

---

## **14.2 Sertifikasyonlar**

Profesyonel gelişimi destekleyen başlıca sertifikalar:

* ISTQB  
* CSTE  
* CTFL  
* Google Software Testing Sertifikaları

---

## **14.3 Kariyer İlerleme Yolu**

Entry Level Tester →Mid Level Tester →Senior Test Engineer →Test Lead / Test Manager →  
Quality Director

 **14.4 Yıldız Notlar** 

# 1\. PR (Pull Request)

Ana koda alınmadan önce değişikliklerin incelendiği ve test edildiği kontrol noktasıdır.  
 PR açıldığında genelde otomatik testler (CI) çalışır.

---

# 2\. CI (Continuous Integration)

Koda her değişiklik geldiğinde otomatik test ve build çalıştırma sürecidir.  
 Amaç: Hatalı kodun erken yakalanması.

---

# 3\. CD (Continuous Delivery / Deployment)

Testleri geçen kodun canlıya hazır hale getirilmesi veya otomatik yayınlanmasıdır.

---

# 🔹 4\. GitHub Actions

GitHub içinde çalışan CI/CD aracıdır.  
 PR açıldığında veya belirli saatlerde testleri otomatik çalıştırabilir.

---

# 5\. Headless Mod

Tarayıcı arayüzü açılmadan test çalıştırmaktır.  
 CI/CD ortamlarında hızlı ve verimlidir.

---

# 6\. Selenium

Web uygulamalarını gerçek tarayıcı üzerinde otomatik test etmeye yarar.  
 Kritik kullanıcı akışları için uygundur.

---

#  7\. Explicit Wait

Elementi değil, beklenen durumu bekler (örneğin: “tıklanabilir olana kadar”).  
Flaky testleri azaltır.

---

# 8\. Flaky Test

Bazen geçen bazen fail olan testtir.  
Genelde senkronizasyon veya async yapı kaynaklıdır.

---

# 9\. Smoke Test

Sistemin temel akışlarının çalışıp çalışmadığını hızlıca test edilmesi. 

---

# 10\. Regression Test

Yeni değişikliklerin eski çalışan özellikleri bozup bozmadığını kontrol eder.

---

# 11\. Nightly Job

Uzun regression testlerinin her gece otomatik çalıştırılmasıdır.  
Gündüz pipeline’ı yavaşlatmamak için kullanılır.

---

# 12\. Async Job (Asenkron İş)

Kullanıcıyı bekletmeden arka planda çalışan işlemdir (örnek: mail gönderme).  
QA, sonucu anında değil tamamlandıktan sonra kontrol eder.

---

# 13\. Queue (Kuyruk)

Async işleri sıraya koyan sistemdir.  
Aynı işin iki kez çalışması (duplicate) riski vardır.

QA kontrolü:

* Aynı isteği tekrar gönder

* Tek kayıt / tek işlem oluştuğunu doğrula

---

# 14\. Caching (Önbellek)

 Sık kullanılan veriyi geçici olarak tutma yöntemidir.  
 Risk: Güncellenmiş verinin eski halinin gösterilmesi (stale data).

---

# 15\. Idempotency

Aynı isteğin birden fazla kez gönderilmesi durumunda sistemin tek sonuç üretmesidir.  
 Özellikle ödeme ve sipariş işlemlerinde kritik öneme sahiptir.

QA testi:

* Aynı request’i tekrar gönder

* Tek state change oluştuğunu kontrol et

---

# 16\. AI Test Yaklaşımı

AI sistemleri deterministik değildir (aynı input farklı output verebilir).

Bu yüzden:

* Birebir doğruluk yerine kabul edilebilirlik kontrol edilir

* Uydurma bilgi (hallucination) test edilir

* Önyargı (bias) kontrol edilir

* Zamanla bozulma (model drift) izlenir

