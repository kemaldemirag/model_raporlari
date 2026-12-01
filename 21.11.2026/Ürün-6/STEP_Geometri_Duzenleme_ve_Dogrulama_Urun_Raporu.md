**ÜRÜN 6 · 01 ARALIK 2026**

# STEP Geometri Düzenleme ve Doğrulama Ürün Raporu

Geçmişsiz STEP katılarında özellik kaldırma ve kart–kasa uyum kontrolünü ölçülmüş kanıtla teslim eden yerel araç ve hizmet

**Ürün kararı**

**Müşterinin STEP dosyasını salt okunur alıp sürümünü, birimini ve şema protokolünü sabitleyen; delik, pah, fillet gibi seçili özellikleri Open CASCADE doğrudan düzenleme algoritmasıyla kaldıran; sonucu katı geçerliliği, hacim dengesi, dış ölçü, topoloji sayısı ve yeniden içe aktarma kontrolleriyle PASS, FAIL veya BLOCK olarak raporlayan; ikinci dilimde KiCad kart STEP'i ile kasa STEP'i arasındaki çakışma ve açıklığı ölçen; düzenlenmiş dosyayı tek sayfalık doğrulama raporu, betik, sürüm ve hash ile teslim eden yerel ürün.**

**Birincil kullanıcı:** Elinde geçmişsiz STEP dosyası olan donanım girişimleri, ürün tasarımcıları, 3B baskı ve CNC hazırlığı yapan ekipler, kasa ile kart uyumunu kontrol etmek isteyen elektronik ekipleri

**İlk teslim:** Tek STEP parçası ve tek düzenleme listesi için doğrulama raporlu sabit kapsamlı düzenleme işi

**Kanıt düzeyi:** Ürün hipotezi (K0-D) — Hiçbir araç bu kayıt için çalıştırılmadı; geometrik doğrulama malzeme, tolerans, üretilebilirlik veya mekanik dayanım kanıtı değildir

**Bağımsızlık:** Ürün 1–5'ten bağımsızdır; yalnız ortak üç klasörden (Araştırma Kayıtları, Referans Listeler, İş İlanları) ve 01.12.2026 derin araştırmasından beslenir

**Drive işlemi:** Model Raporları / Ürün-6 altına yazıldı — 01.12.2026

## 1 Yönetici kararı

Ürün 6 olarak STEP Geometri Düzenleme ve Doğrulama seçilmiştir. Kullanıcı bu adayın Ürün 1'e bir modül olarak değil, ayrı ürün olarak çıkarılmasını istemiştir. 01.12.2026 derin araştırması aynı fikri şimdilik hizmet olarak konumlandırmayı ve önce ücretli küçük işlerle kanıt toplamayı önerir. Bu rapor iki görüşü birleştirir: ürün ayrı tanımlanır, ilk satış biçimi doğrulama raporlu hizmettir ve ürün kararı ancak ücretli teslimlerden sonra yükselir.

Çekirdek iş basittir ve ölçülebilir. STEP dosyası özellik geçmişi taşımaz; bu yüzden bir delik "bastırılamaz", deliği oluşturan yüzeyler silinir ve komşu yüzeyler uzatılarak katı yeniden kapatılır. Open CASCADE'in `BRepAlgoAPI_Defeaturing` algoritması bunu yapar ve FreeCAD, CadQuery ve OCP aynı çekirdeği kullanır. Ürünün asıl değeri düzenlemenin kendisi değil, düzenlemenin doğru yapıldığını sayılarla kanıtlamasıdır.

Bu kanıt gereklidir, çünkü algoritma sessizce başarısız olabilir. Open CASCADE belgesine göre bir özellik kaldırılamazsa sonuç atılır, uyarı üretilir ve şekil değişmeden döner. Açık kaynak brepjs projesinde silindirik delik ve tabanı birlikte seçildiğinde işlemin başarı döndürüp hacmi değiştirmediği kayıtlıdır. Ürün bu durumu yakalamazsa müşteriye değişmemiş dosya teslim edilir.

### Seçim gerekçesi — üç ortak klasör

| **Klasör** | **Doğrudan bulgu** | **Ürün etkisi** |
| --- | --- | --- |
| Araştırma Kayıtları | Codex ECAD–Simülasyon entegrasyon notunda FreeCAD "Python API → parametrik model, STEP" olarak araç matrisinde; Ürün-1 test fikstürü ekinde kitfg'nin PCB çevresinden STEP fikstür plakası üretmesi ve 1 mm prob kaydırma deneyi; SF-Motion kart STEP'i ve SolidWorks montajından URDF üreten exporter; AnyShake için muhafaza CAD'i ve fikstür eksikliği | Araç zinciri ve geometrik fark deneyi tanımlı |
| Referans Listeler | KiCad Temelleri listesinde SF-Motion (KiCad kaynakları ve STEP) ve CoffeeRoaster (3B baskı ve lazer kesim kasa parçaları); test fikstürü ve stencil repoları | Gerçek kart ve kasa girdileri |
| İş İlanları | KiCad 10 prototip tamamlama ilanında 3B mekanik eşleştirme (U26-007 / JOB-E01); ESP32 + HX711 kartında "Basic Enclosure" (JOB-E02); ESP32-C3 pil cihazı incelemesinde mekanik kapsam; 01.12.2026 Upwork "CAD Engineer for .STEP File" ilanı | STEP düzenleme ve kart–kasa uyumu için ayrı talep yönleri |

01.12.2026 STEP ilanı henüz İş İlanları klasörüne kaydedilmedi; bu rapor onu ekran görüntüsü ve derin araştırma raporu üzerinden kullanır.

## 2 Müşteri ve kullanım sınırı

### Birincil müşteri

- Üreticiden veya eski projeden yalnız STEP dosyası kalmış, küçük geometri değişikliği isteyen donanım ekipleri

- Simülasyon, 3B baskı veya CNC öncesi model sadeleştirmesi (delik, fillet, logo kaldırma) isteyen tasarımcılar

- KiCad kartının kasaya sığdığını, montaj deliklerinin ve konnektör açıklıklarının hizalı olduğunu sipariş öncesi görmek isteyen elektronik ekipleri

- Müşterisine düzenlenmiş dosyayla birlikte doğrulama kanıtı teslim etmek isteyen serbest tasarımcılar

### Kullanıcının tamamlamak istediği iş

Elindeki STEP dosyasında yalnız istediği özelliklerin değiştiğini, geri kalan her şeyin aynı kaldığını ve dosyanın kendi CAD aracında sorunsuz açıldığını görmek; kart ile kasanın çakışmadığını sipariş vermeden bilmek; bunu yeniden çalıştırılabilir bir kayıtla belgelemek.

### Kapsam dışı iddialar

- Native SolidWorks, Inventor veya Creo dosyası ve özellik geçmişi üretme

- Parçanın üretilebilirliği, mekanik dayanımı, toleransları veya malzeme uygunluğu

- Teknik resim, GD&T veya PMI'nin düzenleme sonrası korunduğu garantisi

- Diş, yay, karmaşık serbest yüzey veya teğet komşu yüzeylerde algoritmanın her zaman başarılı olacağı

- Müşteri dosyasının bulut servisine, üçüncü taraf yapay zekâ aracına veya portfolyoya izinsiz aktarılması

## 3 Ürün mimarisi

| **Katman** | **Bileşen ve işlev** | **Çıktı** |
| --- | --- | --- |
| Girdi sözleşmesi | STEP şema protokolü (AP203, AP214, AP242), birim, gövde sayısı, renk ve PMI varlığı, dosya hash'i | Sürümlü girdi manifesti |
| Düzenleme listesi | Kaldırılacak özelliklerin yüz kimliği, türü, yarıçapı, ekseni ve ekran görüntüsüyle müşteri onaylı listesi | Kilitli düzenleme planı |
| Düzenleme motoru | OCP / CadQuery üzerinden `BRepAlgoAPI_Defeaturing`; yedek yol FreeCAD Part Defeaturing | Yeni şekil ve uyarı kaydı |
| Doğrulama motoru | `BRepCheck_Analyzer` katı geçerliliği, tek kapalı katı, hacim dengesi, dış ölçü, yüz ve silindir sayısı, fark katısı | Makinece okunur metrikler |
| Yeniden içe aktarma | Çıkan STEP'i yeniden okuyup aynı kontrolleri tekrarlama; birim ve şema protokolü eşleşmesi | Round-trip sonucu |
| Uyum kontrolü (ikinci dilim) | Kart STEP'i ile kasa STEP'i kesişim hacmi; montaj deliği eksen eşleşmesi; konnektör açıklık kutusu | Çakışma ve açıklık bulguları |
| Kanıt paketi | Girdi ve çıktı hash'i, betik commit'i, OCP ve FreeCAD sürümü, komut, uyarılar, metrikler, önce/sonra görselleri | Tek sayfalık rapor ve yeniden koşu paketi |

### Karar kuralları

| **Durum** | **Karar** |
| --- | --- |
| Tüm kontroller tolerans içinde ve round-trip eşleşiyor | PASS |
| Algoritma uyarı verdi, hacim değişmedi veya fark beklenen delik hacmiyle eşleşmiyor | FAIL — sessiz başarısızlık |
| Katı geçersiz, açık kabuk veya birden fazla gövde oluştu | FAIL |
| Düzenleme listesi belirsiz, birim tanımsız, girdi katı değil | BLOCK — işlem başlamaz |
| Teğet veya sığ açılı komşu yüzey nedeniyle kaldırma mümkün değil | BLOCK — elle yüzey yaması veya kapsam dışı |

## 4 İlk ürün kapsamı

### MVP teslimleri

- Tek parça, tek gövde STEP girdisi; AP203, AP214 ve AP242 okuma ve aynı protokolde yazma

- Delik türleri: boydan boya silindirik, düz tabanlı kör, matkap uçlu kör, havşalı ve pahlı delik

- Yarıçap ve eksen konumuna göre yüz seçimi; müşteri onaylı düzenleme listesi

- Doğrulama: katı geçerliliği, hacim dengesi, dış ölçü, yüz sayısı, silindir sayısı, round-trip, fark katısı

- Önce/sonra görselleri ve tek sayfalık İngilizce doğrulama raporu

- Yerel tek komutlu koşu; betik ve sürüm kaydı

### MVP dışında

- Kart–kasa uyum kontrolü; ikinci dilim olarak planlanır

- Montaj dosyaları ve çok gövdeli STEP

- Modellenmiş diş, helisel yüzeyler ve serbest biçimli yüzey yaması

- Renk, parça adı ve PMI'nin XDE düzeyinde korunması

- Native CAD formatına dönüşüm ve parametrik yeniden modelleme

## 5 Doğrulama planı

Aşağıdaki sayılar ölçülmüş ürün sonucu değildir. K1 başlamadan önce ön kayda alınacak önerilen kabul hedefleridir; fixture geometrisi ve toleranslar düzenleme çalıştırılmadan kilitlenir.

| **Aşama** | **Test** | **Önerilen kabul hedefi** |
| --- | --- | --- |
| K1 fixture | 60×40×10 mm blok; 2 adet boydan boya Ø3, 1 adet kör Ø4, 1 adet havşalı delik; STEP'e aktarım | Aynı betik aynı STEP'i ve aynı hacmi üretir; beklenen delik hacimleri önceden hesaplı |
| K1 boydan boya | İki silindirik deliğin kaldırılması | Katı geçerli; hacim artışı π·r²·h toplamına göre göreli fark 10⁻⁶ altında; dış ölçü değişmez |
| K1 kör delik | Duvar ve taban yüzeyinin birlikte seçilmesi | Hacim dengesi tolerans içinde; taban yüzü dahil |
| K1 havşa | Silindir ve konik yüzeyin birlikte seçilmesi | Hacim dengesi kesik koni dahil tolerans içinde |
| K1 sessiz başarısızlık | Kör delikte taban yüzü bilerek seçim dışı bırakılır | Ürün sonucu FAIL olarak işaretler; değişmemiş dosya teslim edilmez |
| K1 sınır | Teğet komşu yüzeyli fillet kaldırma | BLOCK veya FAIL; PASS üretilmez |
| K1 round-trip | Çıkan STEP'in yeniden okunması | Metrikler, birim ve şema protokolü eşdeğer |
| K1 tekrar | İki temiz koşu | Normalize metrikler, karar ve çıktı geometri metrikleri eşdeğer |
| K1 yedek yol | Aynı fixture FreeCAD Part Defeaturing ile | Hacim ve dış ölçü OCP sonucuyla tolerans içinde eşleşir |
| K2 holdout | Geliştirmede kullanılmayan açık lisanslı gerçek parça STEP'leri | Beklenen PASS, FAIL ve BLOCK kararları doğru |
| K2 uyum | Açık lisanslı kart STEP'i ve sentetik kasa; bilerek 1 mm kaydırılmış montaj deliği | Kesişim ve eksen sapması doğru raporlanır |
| K4 hizmet | İlk ücretli STEP düzenleme işi | Müşteri dosyayı kendi aracında açar ve kabul eder |

## 6 Sekiz haftalık geliştirme planı

| **Hafta** | **Çıktı** | **Çıkış kapısı** |
| --- | --- | --- |
| 1 | Girdi sözleşmesi, düzenleme listesi şeması, gizlilik ve lisans matrisi; OCP ve FreeCAD sürümlerinin sabitlenmesi | Tüm alanlar yazılı; araç sürümleri kayıtlı |
| 2 | K1 fixture üretici ve beklenen hacim hesapları | Aynı betik aynı STEP'i üretir |
| 3 | Düzenleme motoru ve uyarı yakalama | Dört delik türü fixture'da kapanır |
| 4 | Doğrulama motoru, round-trip ve fark katısı | Sessiz başarısızlık fixture'ı FAIL |
| 5 | Tek sayfalık rapor ve önce/sonra görselleri | Rapor tüm metrikleri ve kararı gösterir |
| 6 | FreeCAD yedek yol kıyası ve teğet yüzey sınır vakaları | Yedek yol eşleşir; sınır vakaları BLOCK |
| 7 | Kart–kasa uyum prototipi ve K2 holdout seti | Kaydırılmış montaj deliği ve çakışma yakalanır |
| 8 | Hizmet teklif şablonu, müşteri soru listesi ve ilk ücretli iş | K4 kabul kaydı veya açık engel listesi |

## 7 Ticari pilot

İlk satış biçimi yazılım lisansı değil, doğrulama raporlu sabit kapsamlı STEP düzenleme işidir. Müşteri STEP dosyasını, kaldırılacak özelliklerin işaretli ekran görüntüsünü ve istenen çıktı protokolünü sağlar. Teslim; düzenlenmiş STEP, tek sayfalık doğrulama raporu, önce/sonra görselleri ve istenirse betik ile koşu kaydıdır. İkinci teklif biçimi kart–kasa uyum kontrolüdür.

### Piyasa gözlemi

- Upwork'te STEP düzenleme ve sadeleştirme işleri düzenli görünür; bütçeler 25 USD sabitten saatlik 21–50 USD'ye kadar dağınıktır

- 01.12.2026 ilanı saatlik 12–24 USD, bir haftadan kısa; bir saatte 20–50 teklif

- Upwork freelancer ücreti kazancın %0–15'i; teklif başına Connects gerekir

- Küçük STEP işleri tek başına geçim sağlamaz; değerleri ilk iş geçmişi ve kasa, fikstür, kart–kasa uyumu gibi büyük işlere köprü olmalarıdır

### Rakip ve ayrışma

| **Araç** | **Ne yapıyor** | **Bu üründen farkı** |
| --- | --- | --- |
| SolidWorks Delete Face ve Compare | Yüz silme, yama ve geometri karşılaştırma raporu | Ücretli lisans; masaüstü iş akışı |
| FreeCAD Part Defeaturing | Aynı OCCT algoritmasıyla GUI'de özellik kaldırma | Doğrulama ve rapor kullanıcıya kalır |
| KiCad StepUp | Kart ve kasa çakışma kontrolü, iki yönlü kart çevresi eşitleme | Ücretsiz ve olgun; ikinci dilimin doğrudan rakibi |
| Altium MCAD CoDesigner | ECAD–MCAD iki yönlü senkronizasyon | Kurumsal lisans |
| DeFeat, magwave, catallax, brepjs | OCCT defeaturing etrafında açık kaynak akışlar ve hacim kaydı | Açık kaynak; teslim hizmeti ve müşteri raporu yok |

Ayrışma tezi: tek komutla çalışan, sessiz başarısızlığı yakalayan, müşteriye tek sayfalık sayısal kanıt veren yerel akış. Bu tez henüz kanıtlanmadı; rakip araçların çekirdek işlevi ücretsiz veya yaygındır.

### Doğrulanacak ticari varsayımlar

- Müşteri düzenlenmiş dosyanın yanında doğrulama raporuna değer verir ve bunu teklif seçiminde dikkate alır

- STEP-only teslim, native CAD dosyası beklentisi olmadan kabul edilir

- İlk iş sonrası aynı müşteriden veya benzer ilanlardan tekrar talep gelir

- Kart–kasa uyum kontrolü KiCad StepUp'a rağmen ücretli hizmet olarak satılabilir

## 8 Riskler ve durdurma kapıları

| **Risk** | **Kontrol** | **Durdurma veya yeniden tasarım kapısı** |
| --- | --- | --- |
| Sessiz algoritma başarısızlığı | Uyarı yakalama, hacim dengesi ve fark katısı zorunlu | Hacim dengesi doğrulanamıyorsa PASS yok |
| "Orijinal form" belirsizliği | Müşteri onaylı düzenleme listesi ve işaretli ekran görüntüsü | Liste onaylanmazsa iş başlamaz |
| Native dosya beklentisi | İlk mesajda STEP-only teslim sorusu | Müşteri SLDPRT şart koşarsa kapsam dışı |
| Teğet ve karmaşık yüzeyler | Sınır vakalarını BLOCK olarak raporla | Çoğu iş elle yüzey yaması gerektiriyorsa ürün değil danışmanlık |
| Renk, ad ve PMI kaybı | Girdi manifestinde kaydet; müşteriye önceden bildir | Müşteri PMI koruması şart koşarsa XDE dilimi gelene kadar kapsam dışı |
| Portföy eksikliği | K1 fixture raporunu teklif örneği olarak kullan | İlk beş teklifte yanıt yoksa konumlandırmayı yeniden değerlendir |
| Rakip baskısı | Doğrulama raporu ve hız ile ayrış | Müşteriler yalnız en düşük fiyatı seçiyorsa genel ürün durdurulur |
| Lisans | OCP, CadQuery ve FreeCAD lisansları; Fusion ücretsiz sürümünün ticari işte kullanılmaması | Ticari kullanım hakkı olmayan araç teslim zincirine girmez |
| Müşteri dosyası ve IP | Yerel çalışma, saklama süresi, silme kaydı | Yazılı hak yoksa dosya saklanmaz ve portfolyoya alınmaz |

### Go no go kararı

Go: K1 fixture'ında dört delik türü doğru kapanırsa; sessiz başarısızlık ve teğet yüzey vakaları FAIL veya BLOCK olarak yakalanırsa; iki temiz koşu ve round-trip eşleşirse; ilk ücretli STEP düzenleme işi müşteri tarafından kabul edilirse ürün ilerler.

No go veya pivot: müşteriler native CAD dosyası şart koşuyorsa, işlerin çoğu elle yüzey yaması gerektiriyorsa, doğrulama raporu teklif seçiminde fark yaratmıyorsa veya kart–kasa uyumu için KiCad StepUp yeterli görülüyorsa genel ürün durdurulur. Betik ve doğrulama raporu STEP düzenleme hizmeti olarak korunur.

## 9 Açık konular

- K1 fixture betiği henüz çalıştırılmadı; OCP API adları sürüme göre doğrulanmalı

- CadQuery ile renk ve parça adı davranışı doğrulanmadı

- 01.12.2026 STEP ilanı İş İlanları klasörüne kaydedilmedi

- Kart–kasa uyum dilimi için açık lisanslı kasa STEP'i seçilmedi

## 10 Kaynaklar

**A1:** [28.11 Codex ECAD ve Simülasyon Entegrasyonu](https://drive.google.com/file/d/1rdZJva4fDHeXf_-heim0DPNauTnEXQU4/view) — FreeCAD Python API ve STEP araç matrisi

**A2:** [26.11 Ürün-1 Test Fikstürü ve Stencil Repo Eki](https://drive.google.com/file/d/1kw_FLh0QQC6QhfXp4TaRPMbHkGkHtMT5/view) — kitfg STEP fikstür plakası ve geometrik fark deneyi

**A3:** [26.11 SF-Motion, DRV8323 ve URDF Eki](https://drive.google.com/file/d/1N70TN9fHaimZXqyp63l7x0Idgk4hyDpd/view) — solidworks_urdf_exporter2 ve kart STEP'i

**A4:** [25.11 Araştırma Kayıtları Yeniden İnceleme Notu](https://docs.google.com/document/d/1W7VbZSl8KWCd4zmPoCaaGNyXG0KU04BGExpZfZjTHk0/edit) — AnyShake muhafaza CAD'i ve fikstür eksikliği

**R1:** [26.11 Referans Listeler — KiCad Temelleri, PCB Kontrolü ve Motor Sistemleri](https://docs.google.com/document/d/1yS-EWmp0yQTV8ED8w1vbIbd81HcfkD6y3yeH6N4zxpA/edit) — SF-Motion ve CoffeeRoaster

**R2:** [Open CASCADE Modeling Algorithms — Defeaturing](https://dev.opencascade.org/doc/overview/html/occt_user_guides__modeling_algos.html) — Girdi, yüz seçimi, uzatma ve sınırlama

**R3:** [BRepAlgoAPI_Defeaturing sınıf referansı](https://occt3d.com/dev/doc/refman/html/class_b_rep_algo_a_p_i___defeaturing.html)

**R4:** [FreeCAD Part Defeaturing](https://wiki.freecadweb.org/Part_Defeaturing) — GUI yedek yolu

**R5:** [FreeCAD 1.1.4 sürüm notu](https://blog.freecad.org/2026/09/28/freecad-1-1-4-released/)

**R6:** [brepjs PR #2426](https://github.com/andymai/brepjs/pull/2426) — Başarı dönüp hacmi değiştirmeyen defeaturing örneği

**R7:** [OCCT PR #1522](https://github.com/Open-Cascade-SAS/OCCT/pull/1522) — Fillet kaldırma uzatma mesafesi düzeltmesi

**R8:** [SolidWorks — Repair Imported Geometry](https://blogs.solidworks.com/products/solidworks/repair-imported-geometry/) · [SolidWorks Compare](https://help.solidworks.com/2026/english/solidworks/sldworks/t_running_the_compare_utility.htm)

**R9:** [Onshape Delete Face](https://cad.onshape.com/help/Content/PartStudio/delete_face.htm)

**R10:** [KiCad StepUp Workbench](https://wiki.freecadweb.org/KicadStepUp_Workbench) · [Altium MCAD CoDesign](https://resources.altium.com/p/mcad-collaboration-in-altium-designer)

**R11:** [DeFeat](https://github.com/Harishik/defeat-cad) · [magwave PR #13](https://github.com/jblane1000/magwave/pull/13) · [catallax PR #687](https://github.com/BohnBawerick/catallax/pull/687)

**R12:** [STEP AP203 ve AP214 farkları](https://www.partwork.ai/blog/step-ap203-vs-ap214/)

**J1:** [28.11 U26-003…009 İş Akışı ve Final Repo Tahminleri](https://docs.google.com/document/d/13KcFyYPgONOxuC4okT7vj2iD6XyWdS5U3JnQurBZdC0/edit) — U26-007 3B mekanik kontrol

**J2:** [21.11 İş İlanları — Robotik Simülasyon, Sensör Veri QC ve ECAD](https://docs.google.com/document/d/18TaHGVJb4qanClGZ6TJ19CeJLiaM89sIvKSAG9yg_VM/edit) — JOB-E01 3B eşleştirme, JOB-E02 Basic Enclosure

**J3:** [25.11 İş İlanları — PCB Review, Sensor Design ve Endüstriyel Firmware](https://docs.google.com/document/d/188KkKV3eMkYKWm5tJaoQfxfe4KcrLYW1xL9S44ynMYM/edit) — R25-002 ESP32-C3 mekanik kapsam

**J4:** 01.12.2026 Upwork "CAD Engineer for .STEP File" ilanı — ekran görüntüsü; saatlik 12–24 USD, 20–50 teklif

**J5:** [Upwork STEP File Edits](https://www.upwork.com/freelance-jobs/apply/Experienced-Industrial-Designer-Needed-for-STEP-File-Edits_~022024440849845031202/) · [eVTOL sadeleştirme](https://www.upwork.com/freelance-jobs/apply/CAD-Geometry-Simplification-Watertight-Preparation-eVTOL-Model-for-ANSYS-Fluent-Meshing_~022104865192849040366/) · [3D Printable Model](https://www.upwork.com/freelance-jobs/apply/CAD-Designer-for-Printable-Model_~022083583542752680268/)

**J6:** [Upwork Freelancer Service Fee](https://support.upwork.com/hc/en-us/articles/211062538-Learn-about-the-Freelancer-Service-Fee)

### Kaynak kullanım sınırı

İş ilanları tarihli ve tekil talep örnekleridir; pazar büyüklüğü veya satış başarısı kanıtı değildir. Açık kaynak projeler ve forum kayıtları algoritma davranışı ve rakip yetenekleri için referanstır; bildirilen ortam ve sürümlere aittir. 01.12.2026 derin araştırmasındaki teknik iş akışı kaynak destekli hipotezdir ve kod iskeleti çalıştırılmamıştır. Bu rapordaki kabul değerleri önerilen ön kayıt hedefleridir. Bu rapor hazırlanırken araç çalıştırılmadı, STEP dosyası üretilmedi ve ölçüm yapılmadı.
