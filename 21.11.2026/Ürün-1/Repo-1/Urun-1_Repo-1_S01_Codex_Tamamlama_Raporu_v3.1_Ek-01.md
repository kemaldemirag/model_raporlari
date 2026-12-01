# Ürün-1 / Repo-1 / S01 — Codex Tamamlama Raporu

## v3.1 Ek-01 · Kanıtların düzenlenmesi ve teknik öğrenme paketi

**Tarih:** 01.12.2026, Türkiye saati  
**Belge sürümü:** 1.0  
**Belge durumu:** Hazır; kullanıcı denetimi daha sonra yapılacak.  
**Belge türü:** Codex’e verilecek uygulama ve teslim talimatı. Bu ekteki yeni görevlerin yürütüldüğünü bildiren sonuç raporu değildir.  
**Ana yürütme referansı:** Ürün-1 / Repo-1 — Sentez Geliştirme Raporu v3.1 (FINAL), [K01].  
**İnceleme nesnesi:** `solar-cooker-UHasselt/kicad-adafruit-max31865`  
**Sabit referans commit:** `ec28dd515b9990b123d7c3812e8ce4b4e6359162`.

## 1. Görevin amacı

Mevcut S01 teknik incelemesini, kullanıcının daha sonra okuyup denetleyebileceği ve NotebookLM’de çalışabileceği tutarlı bir teslim haline getir. Çalışma üç parçadan oluşur: önemli bulguların kanıt bağlantılarını kontrol etmek, kalan açıklama ve kayıt çelişkilerini belgelemek, gerçek kart üzerinden teknik konu ve soru bankası hazırlamak.

T00–T05’in mevcut sonuçlarını başlangıç olarak kullan. Teknik çalışmayı baştan üretme. Bu ek, v3.1’in tamamlanmış görevlerini tekrar açan yeni bir ana şartname değildir; kalan dokümantasyon ve öğrenme materyallerini tarif eder. Ana belgenin teknik sınırları geçerlidir. Eski v1/v2 planlarından üretim ve yeniden üretim görevleri devralınmaz.

**Rol dağılımı:** Codex bu ekteki teslimleri hazırlar ve kendi çıktı tutarlılığını kontrol eder. Kullanıcı, teslimden sonra teknik değerlendirmeyi ve S01 kapanış kararını verir. Teslim hazırlığı sırasında kullanıcıdan KiCad işlemi, ekran görüntüsü, kaynak araştırması veya bölüm bölüm ön onay beklenmez. Gerçek bir erişim ya da kapsam engeli varsa yalnız ilgili alt iş etkilenir; yapılabilen teslimler hazırlanır.

### 1.1 Ürün–sistem eşleşmesi

| Düzey | Bu çalışmadaki karşılığı |
|---|---|
| İncelenen sistem | RTD/PT100 ile sıcaklık ölçümü ve kayıt zinciri |
| Repo-1’in temsil ettiği alt sistem | MAX31865 tabanlı RTD ölçüm elektroniği ve SPI bağlantısı |
| Kartın sistem sınırı | Sensör bağlantısı, ölçüm elektroniği, besleme ve arayüz bağlantıları; MCU, kayıt yazılımı, kutu ve kalibrasyon ayrı sistem öğeleri |
| Referans kullanım vakaları | Kahve kavurma ve soğuk oda kaydı; v3.1’deki hedefler inceleme ölçütü |
| Ürün-1 ile ilişki | Kart üzerindeki bulgu–kaynak–kanıt eşlemesi, PCB Release Evidence Gate çalışmasının inceleme yöntemini besler |
| Ürün kapısına etkisi | `product_gate_effect: NONE`; bu çalışmadan K1 kabulü türetilmez |

Bu eşleşme [K01], [K02] ve güncel README [K05] ile uyumludur. `kicad-ci` için ayrı bir otomasyon sistemi incelemesi ileride tanımlanabilir. Bu ekte yeni Repo numarası verilmez; Repo-1 dışına görev açılmaz.

## 2. Başlangıç durumu ve kanıt düzeyi

01.12.2026 tarihinde ana rapor, çalışma raporu, kanıt indeksi, güncel `s01-status.json` ve README okunmuştur. Durum dosyası ile rapordaki görev/kabul durumları aynıdır. [K01–K05]

| Kayıt | Okunan durum | Bu ekteki işlem |
|---|---|---|
| T00–T05 | `COMPLETE` | Mevcut teslimleri kullan; yalnız gerekli kanıt bağlantısını incele |
| T06 | `NOT_RUN` | Kullanıcı denetimi gelene kadar bu durumu koru |
| A01–A05 | `COMPLETE` | Mevcut kayıt; bu ek bağımsız kabul onayı vermez |
| A06 | `IN_PROGRESS` | Kullanıcı değerlendirmesi ve kapanış onayı bekliyor |
| S01 / `execution_status` | `IN_PROGRESS` | Kapanış yapılmaz |
| `stage` | `T00_T05_DELIVERED_WAITING_T06` | Yeni teslimlerin açıklaması mevcut kayda eklenebilir |
| `user_analysis_closure.approval_received` | `false` | Kullanıcı kararı olmadan değişmez |
| `product_gate_effect` | `NONE` | Korunur |

Bu durumlar 01.12.2026 başlangıç kaydıdır. Daha sonraki tarihli gerçek kullanıcı değerlendirmesi veya onay kaydı varsa durumu geriye alma; son geçerli kaydı esas alıp farkı belgele. Aşağıdaki “durumu koru” talimatları bu başlangıç koşuluna bağlıdır.

**Kanıt sınırı:** Bu belge hazırlanırken referans CAD yeniden açılmadı; ERC/DRC çalıştırılmadı ve bütün ham dosyalar bağımsız olarak doğrulanmadı. Aşağıdaki teknik değerler mevcut Codex çalışma raporunun bulgularıdır. Görev/durum alanlarının mevcut kayıtta yer aldığı ayrıca okunarak kontrol edildi. [K02–K04]

### 2.1 Devralınacak önemli bulgular

| Konu | Mevcut raporun bildirdiği bulgu | Kullanılacak dayanak |
|---|---|---|
| Kaynak kimliği | Sabit commit; 25 kaynak dosyası, 47 bağımlılık kaydı | `source-inventory.md`, `source-files.csv`, bağımlılık envanteri |
| RTD bağlantısı | Tek dört pinli J2: FORCE+, RTDIN+, RTDIN−, FORCE−; JP1–JP3 bağlantıları | Şema analizi, pin/net tablosu ve kaynak görselleri |
| J1 | 1 `/DRDY`, 2 `/CS_5V`, 3 `/SDI_5V`, 4 `/SDO`, 5 `/SCLK_5V`, 6 VDD, 7 GND, 8 VIN | `component-net-map.csv`, `schematic-pcb-map.csv` |
| Besleme ve girişler | U2 MIC5225-3.3YM5-TR; D1–D3 ve 10 kΩ pull-up bağlantıları; analog besleme yolunda FB1 | Şema analizi ve ilgili ref/pin/net kayıtları |
| R1 | 430 Ω / 0805; Value alanında ±%0,1, Description alanında ±%1; H03 `UNKNOWN` | Hipotez tablosu ve iki alanın kaynak karşılığı |
| Kart sınırı | Edge.Cuts üzerinden 25,40 × 27,94 mm; kaynak kalınlığı 1,60 mm | `pcb-geometry.json`, PCB analizi |
| Şema–PCB eşleşmesi | 71 pin kaydı; 70 bağlantı eşleşmesi, bir açık no-connect | `schematic-pcb-map.csv` |
| Temel ERC/DRC | ERC 5, DRC 15 uyarı; parity ve unconnected item sayıları sıfır | Ham `baseline-erc.json`, `baseline-drc.json`; mevcut komut kaydı |
| Otomasyon | Yerel `config.kibot.yml` yok; üç workflow wrapper’ı ve harici `@v1` çağrıları var | `automation-analysis.md`, yerel YAML dosyaları |
| Bütünlük | 25/25 kaynak ve 273/273 korunan dosyanın değişmediği, 298 kayıtlı manifestlerin aynı olduğu bildirilmiş | Tarihli önce/sonra manifestleri ve bütünlük karşılaştırması |

Tablo özet kaynaktır; bir yanıtı doğrudan doğrulamak için ilgili ham kayıt okunmalıdır. `CONFIRMED` sınıfı kaynak eşleşmesini anlatır; fiziksel çalışma, elektriksel marj veya sistem doğruluğu onayı değildir. [K02, s.1–8]

## 3. Codex’in çalışma sınırı

İzinli iş: mevcut metin/JSON/CSV/görselleri okumak, gerektiğinde sabit kaynak dosyanın ilgili bölümünü statik olarak incelemek, rapor ve soru bankası yazmak, mevcut indeks ve ilerleme açıklamalarına bu teslimleri eklemek. Hazırlanan belgelerin bağlantı ve içerik tutarlılığı kontrol edilir.

Bu ek için yeni clone, KiCad kurulumu, CAD kaydı veya dönüşümü, yeni ERC/DRC, KiBot/CI/`act`/`just` çalıştırması gerekmez. Gerber, drill, üretim BOM/CPL paketi, yeni devre/PCB/firmware, simülasyon ve S02–S06 uygulaması kapsam dışıdır. FabGate, TraceWing ve K1 kayıtları değiştirilmez.

Yeni geniş literatür taraması yapılmaz. Teknik açıklamalar mevcut kaynaklarla desteklenir. Daha önce kullanılan üretici veri sayfasının ilgili bölümü erişilebilir değilse kaynak eksikliği kaydedilir; ikinci el sentez kesin cevap yerine geçirilmez. Erişilen kaynakta olmayan tasarım niyeti, tolerans, EMC sonucu veya saha başarısı tahmin edilerek kapatılmaz.

Mevcut yerel `AGENTS.md` ve gerçek çalışma ağacını başlangıçta oku. Bu belge çalışma dizininin konumunu varsaydırmaz. Kullanıcının mevcut değişikliklerini koru; kaynak veya eski raporları silme, taşıma, sıfırlama ya da üzerine yazma. Bu ekte yeni push, PR veya release görevi yoktur.

## 4. Üç iş paketi

### G01 — Bulguları kanıtlarıyla bağla ve kayıt çelişkilerini açıkla

Önce `s01-status.json`, mevcut teknik rapor ve `evidence-index.md/json` dosyalarını birlikte oku. Bölüm 2.1’deki on konuyu temel alarak kısa bir **iddia–kanıt tablosu** hazırla. Her satırda şu alanlar olsun:

`İddia / rapordaki konum / gerçek dosya ve bölüm-satır-UUID / okunan kanıt / sonuç / açık nokta`.

Sonuç için `KANITLA_EŞLEŞTİ`, `RAPOR_BEYANI`, `ÇELİŞKİ` veya `ERİŞİLEMEDİ` kullan. Bunlar belge içi değerlendirme etiketleridir; `s01-status.json` görev enum’ları değildir. Yalnız dosya adını görmek, içeriği doğrulamak sayılmaz. Hash’in kısa önekini görmek, dosyanın tam SHA-256’sını doğrulamak sayılmaz.

Ham dosyaya yalnız önemli iddiayı desteklemek veya görünür çelişkiyi açıklamak için git. Tekrarlı tam repo taraması ve yeni araç koşusu yapma. Kanıt yoksa iddiayı uygun seviyeye indir; inceleme yapılmış gibi yazma.

Özellikle iki kayıt ayrımını ele al:

1. **Drive teslim kaydı:** Teknik rapor, kanıt indeksi ve durum dosyası eski yükleme reddi kaydını içeriyor. Bu rapor hazırlanırken çalışma PDF’si [K02] ve kanıt indeksi [K03] Drive’da okunabildi. Dolayısıyla “hiç yüklenmedi” anlatımı güncel dosya varlığıyla birlikte açıklanmalıdır. Hangi dosyanın hangi konumda görüldüğünü tarih ve ID ile kaydet. Bu gözlem, bütün teslimlerin veya her kopyanın eşitlendiğini kanıtlamaz. Önceki reddi silme; yeni gözlemi ekle. `drive-sync.json` ancak mevcut dosyalar ve aktarım kayıtları doğrulandığı ölçüde güncellenir.
2. **Klasör görünümü:** İlk T00 raporu yalnız yedi yeni görev dizini bulunduğunu söylüyor. [K06] konumunun 01.12.2026 Drive listesinde eski senaryo dizinleri de görünüyor. Farkı “yerel yürütme anındaki ağaç” ve “sonraki Drive görünümü” olarak kaydet. Kök, zaman veya senkronizasyon farkını kanıtsız biçimde açıklama. Herhangi bir dizini temizleme ya da yeniden düzenleme.

Bütünlük kayıtları tarihsel koşunun kanıtıdır. Dokümantasyon ekledikten sonra eski “298 dosya aynı” sonucunu yeni oturumun ölçümüymüş gibi sunma. Geçmiş manifestleri koru; bu ekte değişen belge dosyalarını ayrıca listele.

**Teslim:** Bölüm 6’daki tamamlayıcı raporun kanıt eşlemesi, kayıt düzeltme notları ve açık konular bölümleri.

### G02 — NotebookLM teknik konu ve soru bankasını hazırla

Eski 102 soruluk konu planı [K07] dijital yeniden üretim, Gerber, BOM/CPL ve üretim otomasyonu başlıkları taşıyor. Aktif S01 için onu aynen sürdürme. Eski planı yalnız bu kapsam farkını anlamak için kullan; ana yürütme belgesi haline getirme.

Yeni dosya, **sekiz teknik başlık altında 24 çekirdek soru** ile **dört açık araştırma sorusu** içerir. Çekirdek soruların başlıkları ve kapsamları aşağıda verilmiştir. Bir soruyu mevcut kaynakla yanıtlamak mümkün değilse “kaynak eksiği” olarak etiketle ve eksik dayanağı yaz. Sayıyı tamamlamak için genel veya tekrarlı sorular ekleme.

| ID | Teknik başlık | Üç çekirdek sorunun odağı | Temel kaynak |
|---|---|---|---|
| N01 | J2 force/sense topolojisi ve JP1–JP3 bağlantıları | Q01: J2’nin dört pininden U1’e bağlantı izleme. Q02: Köprülerin kaynakta kurduğu veya ayırdığı netler. Q03: 2/3/4 tel yönteminin kaynak topolojisi ile fiziksel lehim ve firmware ayarından farkı. | Şema/net haritası, ilgili üretici açıklaması |
| N02 | MAX31865 ratiometrik dönüşümü ve RREF | Q04: `ADC_code`, `R_REF` ve 32768 ilişkisinin anlamı. Q05: Mevcut 400/430 Ω adım karşılaştırmasının söylediği ve söylemediği. Q06: R1 Value–Description çelişkisinin ölçüm doğruluğu yorumuna etkisi. | Mevcut veri sayfası, rapor s.4 ve s.6, R1 kaynak alanları |
| N03 | VIN–VDD yolu, U2 ve FB1 | Q07: VIN’den analog ve dijital besleme uçlarına yol. Q08: C1–C5’in gerçek bağlantıları ve konumlarına göre sınıflandırılması. Q09: Kaynakta görülen filtre topolojisi ile ölçülmüş gürültü bastırma performansının ayrımı. | Şema analizi, kaynak ref/pin/net kayıtları |
| N04 | SPI giriş topolojisi, diyotlar ve pull-up’lar | Q10: SDI/SCLK/CS giriş yollarında D1–D3 ve R6–R8’in eşlenmesi. Q11: SDO/DRDY yollarının girişlerden ayrılması. Q12: Yerel net adı `/` öneki, sinyal polaritesi ve elektriksel seviye uyumluluğunun hangi kanıtlarla anlaşılacağı. | J1/U1 net haritası, ilgili veri sayfası bölümü |
| N05 | Sembol–pin–footprint–pad–net eşleştirmesi | Q13: 71 kayıt, 70 bağlı pin ve bir no-connect sayımının okunması. Q14: U1 exposed pad ve çoklu pad-21 kayıtlarının anlamı. Q15: Şema neti ile PCB pad netinin nasıl karşılaştırıldığı ve bunun sınırı. | CSV eşleme tabloları, PCB/şema analizi |
| N06 | Edge.Cuts geometrisi ve PCB bağlantı öğeleri | Q16: Kart ölçüsünün dört çizgi/dört yaydan çıkarılması. Q17: Edge.Cuts ile courtyard ve montaj deliği isimlerinin ayrılması. Q18: İz, via ve zone kayıtlarının gösterebildiği bağlantı/geometri bilgisi. | `pcb-geometry.json`, mevcut PCB görselleri |
| N07 | ERC/DRC gözlemi, ignored checks ve koordinatlar | Q19: 5 ERC ve 15 DRC uyarısının sınıfları. Q20: Sıfır parity/unconnected sayısının ve ignored checks’in yorum sınırı. Q21: Wire UUID’siyle bulunan kaynak konumu ile ham JSON ölçek farkının kayıt yöntemi. | Ham JSON, komut kaydı, mevcut proje ayarları |
| N08 | Workflow çağrı sınırı ve sistem gereksinimleri | Q22: Yerel wrapper’lardan gerçekten okunan tetikleyici/çağrı bilgisi. Q23: Yerel config yokluğu ve harici `@v1` içeriğinin bilinmemesinin sonuçları. Q24: Kahve/soğuk oda hedeflerinde kartın dışındaki sistem bileşenleri ve eksik kanıtlar. | Otomasyon analizi, boşluk analizi, v3.1 sistem sınırı |

**Dört açık soru ayrı tutulur:**

- U01: R1’in gerçek MPN, tolerans ve TCR bilgisini hangi üretici/parça kaydı kapatır?
- U02: Tasarımcının 430 Ω seçme gerekçesi hangi doğrudan kaynakla doğrulanabilir?
- U03: ERC JSON ile kaynak koordinatları arasındaki 100 kat farkın kök nedeni mevcut kanıttan anlaşılabiliyor mu?
- U04: Harici reusable workflow’un sabit sürümü, gerçek KiBot yapılandırması ve çıktı adımları sonraki bağımsız `kicad-ci` incelemesine nasıl devredilir?

Bu dört soruya varsayımsal kesin cevap yazılmaz; mevcut bilgi, eksik kaynak ve sonraki inceleme yeri belirtilir. U04 bu ek kapsamında harici CI çalıştırma veya yeni repo incelemesi başlatmaz.

#### Her çekirdek sorunun biçimi

Her kayıtta `soru_id`, konu, soru, öğrenme amacı, kısa cevap, gerekçe, kaynak dosya/bölüm veya sayfa, kanıt düzeyi ve varsa açık nokta bulunur. Gözlem ile yorum aynı cevapta eritilmez.

- **KAYNAK_GÖZLEMİ:** Açılmış CAD, CSV, JSON veya gerçek görselde bulunan kart bilgisi.
- **ÜRETİCİ_BİLGİSİ:** Okunmuş üretici belgesinde açıklanan bileşen davranışı; kart üzerindeki fiziksel başarıyı kanıtlamaz.
- **ÇIKARIM:** Gerekçesi ve varsayımı açık yorum.
- **RAPOR_BEYANI:** Şimdilik yalnız mevcut rapordan devralınan, ham kanıtına erişilemeyen bilgi.
- **BİLİNMİYOR:** Eldeki kaynakla cevaplanamayan konu.

Kaynaklara K01 gibi görev-belgesi ID’leri vermek yeterli değildir: nihai yanıtta gerçek dosya ve ilgili bölüm/UUID/satır veya veri sayfası sürümü ve sayfası yazılır. Akademik sentez, gerçek kartın pinini, parça toleransını veya tasarımcının niyetini doğrulayan birincil kanıt olarak kullanılmaz.

En azından gerçek şema, PCB ve mevcut ERC/DRC kaydı üzerinden okuma soruları bulunmalı. Kullanıcıdan yazılım kullanarak yeni kanıt üretmesini isteyen sorular hazırlanmaz. Dosyadaki kısa cevaplar Codex tarafından hazırlanmış kaynaklı çalışma cevaplarıdır; NotebookLM tarafından üretilmiş veya bağımsız doğrulanmış gibi etiketlenmez.

#### NotebookLM kaynak paketi

Soru bankasının başına bir yükleme listesi ekle. Her satırda gerçek dosya adı, kaynak sürümü/commit, hangi soru grubunu desteklediği ve erişim durumu olsun. Mevcut teknik rapor, gerekli şema/PCB görselleri, okunabilir tablo açıklamaları, otomasyon ve boşluk analizleri ile mevcut üretici belgesinin ilgili bölümlerini kullan. Bir repo URL’sinin bütün dosya ağacını otomatik olarak kaynaklaştırdığı varsayılmaz.

Görseller gerçek GUI görüntüsü, KiCad dışa aktarımı ve temsili diyagram olarak mevcut türleriyle etiketlenir. Yeni görsel üretimi zorunlu değildir. Tabloların öğrenme için gerekli satırlarını Markdown içinde okunabilir biçimde aktar; özgün dosya ve kaynağı belirt.

Dosyanın sonuna şu hazır kullanım istemini ekle:

> Yalnız yüklediğim Repo-1/S01 kaynaklarını ve bu soru bankasının N01–N08 kapsamını kullan. Önce N01–N04, sonra N05–N08 üzerinden ilerle. Her yanıtta dayandığın dosya ve bölüm/sayfayı göster; doğrudan gözlem, üretici bilgisi, çıkarım ve bilinmeyeni ayır. Kaynakta karşılığı olmayan pin, net, parça toleransı, tasarım niyeti veya sistem performansı uydurma. Gerçek görsellerle temsili diyagramları ayırt et. R1 çelişkisini, ERC koordinat farkını ve harici workflow bilgisinin sınırını koru. Öğrenme sorularını kullanıcı kabulü, fiziksel doğruluk veya K1 onayı sayma.

**Teslim:** `05_Manual_Review_Guide/S01-NotebookLM-Teknik-Konu-ve-Soru-Bankasi.md`.

### G03 — Kullanıcı denetimi için teslimi tamamla

Tamamlayıcı raporda kısa bir okuma sırası ver: sistem bağlamı → kartın bağlantıları → PCB eşlemesi → ERC/DRC gözlemi → otomasyon sınırı → açık konular → soru bankası. Her adım mevcut gerçek dosyaya bağlansın.

Kullanıcı değerlendirme alanlarını `06_Review_Evidence/user-review.md` içinde koru. Geri bildirim, değerlendiren kişi, değerlendirme tarihi ve kapanış kararı alanlarına gerçekleşmemiş değer yazma. Hazırlanacak soru veya kontrol listesinin varlığı, kullanıcının onu incelediği anlamına gelmez.

Yeni dosyaları mevcut `review-evidence-index.md` ve ana kanıt indeksine ekle. Eski kanıt ID’lerini ve hash’lerini yeniden numaralandırma. Yeni dosyaların tam hash’leri yerel baytlardan hesaplanabiliyorsa mevcut indeks şemasına göre ekle; bir hash alanına tahmini değer yazma. İndeksin kendi hash’ini kendi içine yazıp döngü oluşturma.

`s01-status.json` tek görev/kabul kaydı olmaya devam eder. T06, A06 ve S01 kapanış değerlerini koru. Bu ekin teslimlerini mevcut şemaya uygun `output_files`, `evidence` ve `next_step` açıklamalarında ilişkilendir; tarihsel yürütme bilgilerini yeniden yazma. Şemayı değiştirmeyi gerektiren ayrı durum sistemi veya yeni `READY_FOR_REVIEW` enum’u oluşturma. “Ek teslimler hazır; kullanıcı denetimi bekleniyor” ifadesi açıklama metninde kullanılabilir.

**Teslim:** İki yeni belge, güncellenmiş ilgili indeksler ve hangi dosyanın değiştiğini açıklayan kısa sonuç bildirimi. Kullanıcı denetimi tamamlanana kadar S01 açık kalır.

## 5. Açık konuların nasıl ele alınacağı

| Açık konu | Bu turdaki işlem | Kapanışa etkisi |
|---|---|---|
| R1 tolerans/MPN/TCR ve 430 Ω gerekçesi | Çelişkiyi kaynağıyla koru; teorik yorumda varsayım kullanılıyorsa etiketle | Belgelenmiş bilinmeyen olarak kullanıcıya sunulur |
| ERC koordinat ölçeği | Ham JSON ile kaynak UUID konumunu yan yana göster; nedeni bilinmiyorsa açık bırak | Yeni ERC koşusu zorunluluğu oluşturmaz |
| Montaj deliği nominal isim farkı | Value, footprint adı ve fiziksel ölçü iddiasını ayır | Fiziksel montaj doğrulanmış sayılmaz |
| Kütüphane farkları ve dış varlık lisansları | Mevcut kayıt kadar açıkla | Donanım veya yeniden dağıtım onayı çıkarılmaz |
| Harici `@v1` workflow içeriği | Bilgi sınırını ve sonraki çalışma sorusunu yaz | S01 teslimini geniş bir CI araştırmasına dönüştürmez |
| Sensör/kablo, kutu, kalibrasyon ve uygulama hedefleri | Kart dışındaki gereksinimleri boşluk analizine bağla | ±1 °C / ±0,5 °C hedeflerinin sağlandığı söylenmez |
| Erişilemeyen önemli kanıt | İddianın güven düzeyini düşür; dosya/yol ve etkisini belirt | İlgili belge bölümü eksik olarak teslim edilebilir |

Bir bilinmeyenin açıkça belgelenmesi, analizin eksik yapılmasıyla aynı değildir. Buna karşılık kanıtsız bir iddiayı “doğrulandı” diye yazmak teslim kusurudur. Tüm bilinmeyenleri çözmek bu ekin bitiş koşulu değildir; bilinmeyenin hangi sonuca sınır koyduğu anlaşılır olmalıdır.

## 6. Dosyalar ve yerleşim

Mevcut çalışma alanında doğrulanan `002-Proje Çıktıları/repo-1-max31865-study/` kökünü kullan. Gerçek kök farklıysa preflight kaydındaki doğrulanmış yolu esas al; yeni bağımsız repo veya paralel S01 ağacı oluşturma.

| Dosya | İçerik | İşlem |
|---|---|---|
| `05_Manual_Review_Guide/S01-Tamamlayici-Inceleme-Raporu.md` | Durum özeti, iddia–kanıt tablosu, kayıt çelişkileri, sistem sınırı, açık konular, kullanıcı okuma sırası ve değişen dosyalar | Yeni teslim |
| `05_Manual_Review_Guide/S01-NotebookLM-Teknik-Konu-ve-Soru-Bankasi.md` | Sekiz konu, 24 çekirdek soru, dört açık soru, kaynak listesi, cevapların kanıt düzeyi ve kullanım istemi | Yeni teslim |
| `05_Manual_Review_Guide/evidence-index.md/json` | Yeni dosyalar ve kanıt bağlantıları | Mevcut şemada hedefli ekleme |
| `06_Review_Evidence/review-evidence-index.md` | Kullanıcının denetleyeceği yeni teslimlere bağlantı | Hedefli ekleme |
| `06_Review_Evidence/user-review.md` | Gerçek geri bildirim ve kapanış alanları | Mevcut içeriği koru; değerlendirme beklediğini göster |
| `s01-status.json` | Tek görev/kabul kaydı | Yalnız ek teslim açıklaması ve kanıt yolları |

Ana v3.1 PDF’si, eski teknik rapor ve ham ERC/DRC dosyaları tarihsel referans olarak korunur. Çelişkilere düzeltme notu yeni raporda verilir. PDF/DOCX kopyaları ve ek klasörler bu iş için zorunlu değildir. Aynı isimli yeni teslim zaten varsa içeriğini oku; kullanıcı değişikliklerini koruyarak gereken eklemeyi yap, körlemesine üzerine yazma.

## 7. Teslim ölçütleri

Bu ölçütler ek dokümantasyonun hazır olup olmadığını belirler; A01–A06’nın yerine geçmez.

1. **Mevcut durum tutarlılığı:** Çalışma raporu, durum dosyası ve tamamlayıcı rapor arasındaki görev durumları uyumlu veya farkları açıkça kayıtlı.
2. **İzlenebilir teknik iddialar:** Bölüm 2.1’deki on konu gerçek kanıta bağlanmış veya kanıt eksiği/çelişki etiketi taşıyor.
3. **Dar ve teknik soru bankası:** N01–N08 kapsamı tamam; sorularda kaynak, kısa cevap, gerekçe ve kanıt sınırı var. Kaynaksız cevap üretilmemiş.
4. **Açık konular görünür:** R1, ERC ölçeği, dış workflow ve sistem hedefleri kesin sonuç gibi kapatılmamış.
5. **İndeks erişimi:** Yeni dosya yolları mevcut ağaçla uyumlu; bağlantılar çözümleniyor. Gerçek görsellerin türü anlaşılır.
6. **İnceleme rolü korunmuş:** Kullanıcının geri bildirimi ve onayı gerçekleşmiş gibi yazılmamış; T06/A06/S01 otomatik tamamlanmamış.
7. **Değişiklik izi:** Değişen belge dosyaları listeli; kaynak CAD ve ham ölçüm/gözlem kayıtları bu işte değiştirilmemiş.

Kontrol bir kez yapılır; somut bir hata bulunursa yalnız ilgili bölüm düzeltilip yeniden kontrol edilir. Ek test altyapısı, yeni parser veya tekrar üretim koşusu kurulmaz. Teslimde G01–G03 için yapılan iş ve kalan engel açıklanır; durum açıklaması ile kullanıcı kabulü birbirine karıştırılmaz.

## 8. Codex’e verilecek başlangıç emri

> Ürün-1 / Repo-1 / S01 için bu v3.1 Ek-01 raporunu uygula. Ana v3.1 yürütme sözleşmesini ve mevcut yerel AGENTS.md dosyasını oku. `s01-status.json`, teknik rapor ve kanıt indeksini başlangıç al; T00–T05’i yeniden yürütme. G01–G03 kapsamında iddia–kanıt eşlemesini, tamamlayıcı inceleme raporunu ve N01–N08 teknik konu/soru bankasını hazırla. Önceliğin gerçek kartın anlaşılması ve kullanıcının daha sonra kanıtları izleyebilmesidir. Mevcut bulguları kaynak gözlemi, üretici bilgisi, çıkarım, rapor beyanı ve bilinmeyen olarak doğru etiketle. Kaynak yetersizliğini görünür bırak; kapsamı genişletme. Teslimleri mevcut S01 yollarına koy, ilgili indeksleri güncelle ve değişen dosyaları bildir. Kullanıcıdan bölüm bölüm ön onay isteme. Bu turda gerçekleşmemiş kullanıcı değerlendirmesi kaydetme. Başlangıçtaki T06 NOT_RUN, A06 IN_PROGRESS ve S01 IN_PROGRESS durumlarını yalnız daha sonraki gerçek kullanıcı değerlendirmesi/onayı değiştirmişse o kaydı esas al; hiçbir durumu geriye alma. product_gate_effect NONE korunur. Son mesajında iki teslimin yollarını, yapılan işleri, açık konuları ve güncel kullanıcı denetimi durumunu belirt.

## 9. Kaynak kaydı

Bu belgedeki başlangıç durumu 01.12.2026 tarihinde erişilen kayıtlara dayanır. Aşağıdaki belgelerin güncel sürümleri tekrar okundu; önceki sohbet özeti tek kanıt olarak kullanılmadı.

| ID | Kaynak | Bu rapordaki kullanımı |
|---|---|---|
| K01 | [Ürün-1 / Repo-1 — Sentez Geliştirme Raporu v3.1 (FINAL)](https://drive.google.com/file/d/1XM0iV7kUvrKRB3irNr68vemUdy5MAVt_/view) | Rol, sistem sınırı, izinler, T00–T06 ve A01–A06 tanımları; 11 sayfa |
| K02 | [01.12.2026 Repo-1 S01 v3.1 Çalışma Raporu](https://drive.google.com/file/d/11neL0RuTUlonPAwjhe9b66JK4bs5QrmZ/view) | Teknik sonuç beyanları, açık konular, bütünlük ve teslim kaydı; 8 sayfa |
| K03 | [S01 v3.1 kanıt indeksi](https://docs.google.com/document/d/1UzY4_pd1lG6nzwqJuxk2U27GlDxPLnr6/edit) | E001–E045 dosya eşlemesi, görsel türleri ve tarihsel teslim notu |
| K04 | [s01-status.json](https://drive.google.com/file/d/1YLDPQD1rkvM9SMw3zwgvmDw0DzYgycuL/view) | Tek durum kaydı; içerik `updated_utc`: 2026-12-01T01:22:57.757707+00:00; Türkiye saati 04:22:57 |
| K05 | [Güncel Repo-1 README](https://docs.google.com/document/d/15R3bKGX__Xtljk8I5USD3OzB9UGs11d5/edit) | Ürün–sistem eşleşmesi, mevcut durum ve yerel inceleme dosyalarının sınırı |
| K06 | [Mevcut Repo-1 çıktı konumu](https://drive.google.com/drive/folders/1nYr_biFIQKd-xNTsHuVU-5214IBaajg4) | 01.12.2026 klasör görünümü; yerel yürütme ağacıyla aynı olduğu varsayılmadı |
| K07 | [30.11.2026 S01 NotebookLM Soru Bankası Konu Başlıkları](https://chatgpt.com/library?file_id=libfile_bbf7e4eeebac81918bc73e3ea698bba4&account_id=personal) | Eski 102 soruluk planın kapsam farkı; yürütme kaynağı değil |

**Belgenin bitişi:** Codex’e verilecek ek görev raporu hazırlanmıştır. G01–G03 teslimleri, kullanıcı denetimi ve S01 kapanışı bu belgenin oluşturulmasıyla gerçekleşmiş sayılmaz.
