# Proje: UstaPlatform - Þehrin Uzmanlýk Platformu

Bu proje, Nesne Yönelimli Programlama ve Ýleri C# dersi kapsamýnda geliþtirilmiþtir. Arcadia þehrindeki uzmanlar (usta) ile vatandaþ taleplerini eþleþtiren; dinamik fiyatlama ve akýllý rota planlama özelliklerine sahip, geniþletilebilir ve açýk uçlu bir platformdur.

Projenin temel amacý, katý kurallar yerine, yeni iþ kurallarýnýn (özellikle fiyatlama) sisteme **uygulamayý yeniden derlemeden** eklenebildiði bir **Plug-in (Eklenti) Mimarisi** kurmaktýr.

## 1. Kurulum ve Çalýþtýrma Adýmlarý

Proje, ana uygulama (`UstaPlatform.App`) ve bu uygulamaya dinamik olarak baðlanan kural DLL'lerinden oluþur.

### Kurulum

1.  Proje klonlandýktan sonra Visual Studio'da `.sln` dosyasý açýlýr.
2.  `Build` -> `Build Solution` (Çözümü Derle) seçeneði ile tüm projeler (ana uygulama ve kural projeleri) derlenir.
3.  Ana uygulama olan `UstaPlatform.App` projesinin çalýþtýðý dizine gidin (Genellikle `.../bin/Debug/netX.X`).
4.  Bu dizin içinde `plugins` adýnda yeni bir klasör oluþturun.

### Çalýþtýrma

1.  Derlediðiniz kural projelerinin (Örn: `UstaPlatform.Rules.Default.dll` ve `UstaPlatform.Rules.Indirim.dll`) `.dll` dosyalarýný bulun (kendi `bin/Debug` klasörlerindedir).
2.  Bu `.dll` dosyalarýný, `UstaPlatform.App.exe`'nin yanýna oluþturduðunuz `plugins` klasörünün içine kopyalayýn.
3.  `UstaPlatform.App.exe` dosyasýný çalýþtýrýn (veya Visual Studio'dan projeyi baþlatýn).

Uygulama baþladýðýnda, otomatik olarak `plugins` klasörünü tarayacak, bulduðu tüm kural DLL'lerini yükleyecek ve fiyat hesaplamasýna dahil edecektir.

## 2. Tasarým Kararlarý ve Mimari

Proje mimarisi, SOLID prensiplerine ve proje rehberinde belirtilen C# özelliklerine baðlý kalarak tasarlanmýþtýr.

### A. SOLID Prensipleri

* **Tek Sorumluluk (SRP):** Çözüm, farklý sorumluluklara göre katmanlara ayrýlmýþtýr:
    * `UstaPlatform.Domain`: Sadece temel varlýklarý (`Usta`, `Talep`, `IsEmri` vb.) ve bunlara ait kurallarý (`Route`, `Schedule`) barýndýrýr.
    * `UstaPlatform.Pricing`: Fiyatlandýrma motorunun sözleþmesini (`IPricingRule`) tanýmlar.
    * `UstaPlatform.Infrastructure`: Statik yardýmcýlar (`Guard`, `MoneyFormatter`) gibi altyapýsal kodlarý içerir.
    * `UstaPlatform.App`: Ana uygulamayý, demo akýþýný ve `PricingEngine`'i (Fiyatlama Motoru) çalýþtýrýr.
    * `UstaPlatform.Rules.*`: Her biri `IPricingRule` uygulayan, ayrý ayrý derlenebilen kural DLL'leridir.

* **Açýk/Kapalý Prensibi (OCP) - (En Kritik Tasarým):** Projenin kalbini bu prensip oluþturur. `PricingEngine` (Fiyatlama Motoru), yeni bir fiyat kuralý eklendiðinde (örn: Akþam tarifesi, sadakat indirimi) deðiþtirilmeye *kapalýdýr*. Ancak yeni kurallarýn eklenmesine *açýktýr*. Bu, `PricingEngine`'in `IPricingRule` arayüzüne baðýmlý olmasýyla saðlanýr.

* **Baðýmlýlýklarýn Tersine Çevrilmesi (DIP):** `UstaPlatform.App` içerisindeki `PricingEngine` gibi üst seviye modüller, somut kural sýnýflarýna (Örn: `HaftasonuEkUcretiKurali`) doðrudan baðýmlý deðildir. Bunun yerine, `UstaPlatform.Pricing` projesinde tanýmlanan `IPricingRule` arayüzüne baðýmlýdýr.

### B. Plug-in (Eklenti) Mimarisi Nasýl Çalýþýyor?

Projenin en kritik teknik gereksinimi, ana uygulama kodunu (`UstaPlatform.App`) deðiþtirmeden sisteme yeni fiyat kurallarý ekleyebilmektir.

Bu mimari, **System.Reflection** kütüphanesi kullanýlarak þu adýmlarla çalýþýr:

1.  **Arayüz (Sözleþme):** `UstaPlatform.Pricing` projesinde `IPricingRule` adýnda bir arayüz tanýmlanmýþtýr. Fiyata etki edecek her kural bu arayüzü uygulamak zorundadýr.
2.  **Tarama (Reflection):** `UstaPlatform.App` içindeki `PricingEngine` sýnýfý, `LoadRules()` metodu çaðrýldýðýnda `plugins` klasörünü tarar.
3.  **Yükleme:** Klasördeki her `.dll` dosyasýný `Assembly.LoadFrom()` ile hafýzaya yükler.
4.  **Keþfetme:** Yüklediði `Assembly` (DLL) içindeki tüm tipleri (`.GetTypes()`) gezer ve `IPricingRule` arayüzünü uygulayan sýnýflarý bulur.
5.  **Örnekleme (Instance):** Bulduðu her kural tipinden `Activator.CreateInstance()` ile bir nesne yaratýr ve bunlarý bir listeye (`List<IPricingRule>`) ekler.
6.  **Çalýþtýrma (Composition):** `CalculateFinalPrice()` metodu, temel fiyattan baþlayarak bu listedeki her kuralý *ardýþýk olarak* çalýþtýrýr ve nihai fiyatý hesaplar.

Bu tasarým sayesinde, `plugins` klasörüne `IPricingRule` arayüzünü uygulayan yeni bir `.dll` (Örn: `BayramIndirimi.dll`) býrakýp uygulamayý yeniden baþlatmak, bu kuralýn **ana kodda hiçbir deðiþiklik yapmadan** otomatik olarak devreye girmesini saðlar.

### C. Ýleri C# Özellikleri

* **init-only:** `IsEmri`, `Talep` gibi varlýklarýn `ID` ve `KayitZamani` gibi alanlarý, nesne oluþturulduktan sonra deðiþtirilemesin diye `init` olarak tanýmlanmýþtýr.
* **Dizinleyici (Indexer):** `Schedule` sýnýfý, `Schedule[DateOnly gun]` sözdizimini kullanarak o güne ait iþ emirleri listesine kolay eriþim saðlar.
* **Özel IEnumerable Koleksiyonu:** `Route` sýnýfý, `IEnumerable<(int X, int Y)>` arayüzünü ve `Add(int X, int Y)` metodunu uygulayarak, `new Route { {10, 20}, ... }` þeklinde koleksiyon baþlatýcýlarýn (initializers) kullanýlmasýna izin verir.

## 3. Kýsa Demo Akýþý (Çýktý)

Aþaðýdaki konsol çýktýsý, proje rehberinde istenen senaryoyu göstermektedir:

1.  Uygulama çalýþýr ve `plugins` klasörünü tarar.
2.  Hem `UstaPlatform.Rules.Default.dll` (Hafta Sonu Kuralý) hem de sonradan eklenen `UstaPlatform.Rules.Indirim.dll` (Sadakat Ýndirimi Kuralý) bulunur ve yüklenir.
3.  Senaryo 3'te (Hafta sonu + Sadýk Vatandaþ), her iki kuralýn da ana kod deðiþmeden otomatik olarak fiyat hesaplamasýna dahil olduðu görülmektedir.


UstaPlatform - Þehrin Uzmanlýk Platformu Baþlatýlýyor...
=====================================================
[Engine] Kural (Plug-in) klasörü taranýyor: C:\Users\PC\source\repos\UstaPlatform.App\bin\Debug\net8.0\plugins
[Engine] KURAL YÜKLENDÝ: Hafta Sonu Ek Ücreti (UstaPlatform.Rules.Default.dll)
[Engine] KURAL YÜKLENDÝ: Sadakat Ýndirimi (Loyalty Discount) (UstaPlatform.Rules.Indirim.dll)
[Engine] Toplam 2 kural yüklendi.
------------------------------------------
FÝYAT HESAPLAMA BAÞLADI (ID: 3792)
 -> Temel Hizmet Bedeli: 100,0TL
 -> NÝHAÝ FÝYAT: 100,0TL
------------------------------------------
------------------------------------------
FÝYAT HESAPLAMA BAÞLADI (ID: 1152)
 -> Temel Hizmet Bedeli: 100,0TL
 -> KURAL UYGULANDI (Hafta Sonu Ek Ücreti): 120,000TL
 -> NÝHAÝ FÝYAT: 120,000TL
------------------------------------------
------------------------------------------
FÝYAT HESAPLAMA BAÞLADI (ID: 8298)
 -> Temel Hizmet Bedeli: 100,0TL
 -> KURAL UYGULANDI (Hafta Sonu Ek Ücreti): 120,000TL
 -> NÝHAÝ FÝYAT: 120,000TL
------------------------------------------

... Diðer C# Özellikleri Demosu ...
Ali Usta'nýn 26.10.2025 takvimindeki iþ sayýsý: 1
Ali Usta'nýn Günlük Rotasý:
 -> Durak (X: 10, Y: 20)
 -> Durak (X: 30, Y: 40)
 -> Durak (X: 50, Y: 60)

=====================================================
UstaPlatform Demo Akýþý Tamamlandý.