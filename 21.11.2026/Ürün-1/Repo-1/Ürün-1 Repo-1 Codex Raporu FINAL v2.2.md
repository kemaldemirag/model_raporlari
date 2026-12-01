# Ürün-1 / Repo-1 — Codex İş Akışı ve Görev Planlaması

30.11.2026 \| FINAL v2.2 \| Teknik yürütme: NOT\_RUN

# 1\. Amaç ve revizyon kararı

Bu belge FINAL v2.1 yerine yürütme sözleşmesi olarak geçer. v2.1 ve önceki revizyonlar tarihsel olarak korunur. Kullanıcı Codex'e gerekli yerel erişimi verecektir. Codex uygulayıcı, kullanıcı teknik inceleyici ve kapanış onaylayıcısıdır. Kullanıcıdan KiCad işlemleri, ekran görüntüsü üretimi veya kaynak araştırması beklenmez. Kullanıcı yalnız erişim, gerekli kapsam kararları, inceleme ve geri bildirim sağlar.  
Repo-1, gofret fırını sıcaklık ölçümü bağlamında MAX31865 referans kartı üzerinden teknik öğrenme ve uygulamalı mühendislik incelemesi için tek modüler çalışma iskeletidir. Gofret hattında bu kartın gerçekten kullanıldığı doğrulanmış değildir. Referans: solar-cooker-UHasselt/kicad-adafruit-max31865; araştırma kaydındaki aday commit ec28dd515b9990b123d7c3812e8ce4b4e6359162. Commit, lisans, bağlı kitaplıklar ve yerel araç sürümleri henüz doğrulanmadı.

Ürün-1 (PCB Release Evidence Gate) kartın üretim paketi denetimine yönelik ayrı ürün çekirdeğidir. FabGate denetim motoru, TraceWing kanıt/izlenebilirlik katmanıdır. Repo-1 bir uygulama ve öğrenme alanıdır; ürün çekirdeği değildir. S02 doğrudan ürün bağlamı sağlar; S01, S03–S06 hazırlık veya kullanım bağlamıdır. Mevcut resmî K1 planı, sentetik fixture'lar ve K1 sonrası AnyShake Explorer harici holdout sırası korunur. Repo-1 incelemesi K1 geçişi veya ürünün ticari/elektriksel başarısı olarak sunulamaz.

Aktif tek kapsam S01: mevcut MAX31865 referans şema ve PCB tasarımının araç destekli analizi, gerçek görselleri ve incelenmeye hazır teknik teslimi. WIP=1. Yeni kart tasarımı veya üretim doğrulaması değildir.

# 2\. Çalışma alanı

# Dokümantasyon kökü: 001-Kayıt Notları ve Dokümantasyon/002-Proje Dokümantasyonu/Repo-1-MAX31865/

Kök README.md ve KAYNAKLAR.md korunur. Her senaryo altında README.md, TECHNICAL-TOPICS.md, WORKFLOW.md, TASK-PLAN.md, REFERENCES.md, ACCEPTANCE.md bulunur. S01-PLAN.md içeriği kayıpsız korunur ve S01 planına bağlanır. S02–S06 belgeleri plan niteliğindedir; doğrulanmamış kabul eşikleri veya teknik sonuçlar uydurulmaz.

S01\_ECAD\_Analysis — ACTIVE: şematik, PCB, footprint, KiBot/CI, manuel inceleme.  
S02\_Manufacturing\_Verification — DEFERRED: ERC/DRC, Gerber/Excellon, BOM/CPL/DNP, üretici gereksinimleri, KiBot/HyperDRC/Gerbonara; Ürün-1 bağlantısı.  
S03\_Mathematical\_Model — DEFERRED: PT100 direnç-sıcaklık, ADC, ölçüm hatası ve belirsizlik.  
S04\_Hardware\_Design — DEFERRED: RTD, MCU, SPI, izolasyon, besleme, filtreleme, endüstriyel arayüzler.  
S05\_Process\_Control — DEFERRED: sıcaklık ölçüm zinciri, termal model, geri besleme, PID, PLC.  
S06\_System\_Simulation — DEFERRED: sensör/aktüatör, konveyör, konumlandırma, durum makinesi, SCADA.

Çıktı kökü: 002-Proje Çıktıları/repo-1-max31865-study/  
00\_Preflight — T00: yetkili kök ve araç envanteri.  
01\_Source\_Inventory — T01: kaynak kimliği, lisans, dosya ve bağımlılıklar.  
02\_Schematic\_Analysis — T02: blok, bileşen, pin, net.  
03\_PCB\_Analysis — T03: footprint, pad, katman, Edge.Cuts.  
04\_KiBot\_CI\_Analysis — T04: mevcut yapılandırma ve iş akışı.  
05\_Manual\_Review\_Guide — T05: bütünleşik görsel teknik inceleme raporu ve kontrol soruları.  
06\_Review\_Evidence — T06: Codex kanıt indeksi, kullanıcı değerlendirmesi ve açık sorular.  
Kök dosyaları: README.md, AGENTS.md, PROJECT-MANIFEST.json, s01-status.json, .gitignore. Kaynak rapor ve SOURCE.json kayıpsız biçimde dokümantasyon kaynak alanına veya T01 ile ilişkili kaynak kaydına taşınır; eski göreli bağlantılar güncellenir. Manuel şablon T06 alanına alınır. Teknik kaynak CAD dosyaları değiştirilmez.

S01 teknik başlıkları: MAX31865 mimarisi; PT100/RTD bağlantıları; referans direnç; besleme/filtreleme; SPI; pin/net; footprint/pad; katman/Edge.Cuts; KiCad kütüphaneleri; KiBot/CI. NotebookLM ayrı konu planı bu başlıklara bağlanabilir.

Mevcut yedi çıktı dizini korunur; 05\_Manual\_Review\_Guide adı uyumluluk için korunur ancak içeriği hazır teknik inceleme teslimidir. Yeni senaryo dizini veya bağımsız repo açılmaz. Drive'da görülen eski sekiz dizin ve çift kayıtlar yerel ağaçla karşılaştırılır; doğrulanmamış silme yapılmaz. Güncel durumun tek kaydı kökteki s01-status.json'dır. S01 dokümantasyonu, AGENTS.md, manifest, NEXT-TASKS ve DECISIONS yeni yetkiye uyarlanır; v2.1 kaynakları tarihsel tutulur. Ürün çekirdeği ve K1 kayıtları değiştirilmez.

# 3\. Yetki ve güvenli araç kullanımı

# Kullanıcı erişimi sağladıktan ve yürütme emrini verdikten sonra Codex T00–T05'i bağımlılık sırasıyla tek çalışma oturumunda tamamlayabilir; her görev için ayrı kullanıcı onayı gerekmez. T00–T01'de kaynak kimliği ve araç erişimi doğrulanmadan T02'ye geçilmez. Aday commit ile gerçek HEAD farklıysa veya lisans/bağımlılık/AGENTS çatışması varsa ilgili görev BLOCKED; kullanıcıdan yalnız gerekli karar istenir.

İzinli: gerçek repo dosyalarını ve üretici veri sayfasını araştırmak; mevcut KiCad GUI/CLI araçlarını kullanmak; şemayı ve PCB'yi açmak, yakınlaştırmak, katman görünürlüğünü değiştirmek, cross-probe yapmak; ekran görüntüsü almak; yalnız inceleme amaçlı SVG/PDF/PNG şema ve PCB görselleri çıkarmak; kaynak dosyaları statik olarak çözümlemek; mevcut KiBot/CI YAML dosyalarını okumak; analiz tabloları, diyagramlar, raporlar ve kanıt manifesti yazmak. Çıktılar yalnız yetkili S01 yollarına yazılır. Kaynak üzerinde yazma yapılmaz; GUI/CLI yan etkileri için yetkili geçici kopya kullanılır. Kaydetme/dönüştürme uyarısı varsa iptal et; otomatik yükseltme yapma. Önce/sonra kaynak dosya SHA-256 ve Git durumu kaydedilir; beklenmeyen değişiklikte dur, kullanıcı değişikliklerini geri alma. Ekran görüntülerinde yalnız proje içeriği; kişisel veri veya başka uygulama içeriği yok.  
Yasak: yeni şema/PCB/footprint/firmware, üretim Gerber/drill/BOM/CPL paketi, ERC/DRC koşusu, KiBot/CI yürütme, test/simülasyon, otomatik düzeltme, kurulum veya sistem ayarı, klon/fetch/checkout/reset/clean/stash, alt modül güncelleme, push/PR/release, fiziksel sipariş. Bunlar ayrı yetki gerektirir. Mevcut araç yoksa kurulum yapmadan BLOCKED bildir. Görsel export yalnız inceleme amaçlıdır, üretim exportu değildir. Gerçek araç erişimi yoksa statik bulguları ayrı teslim et; GUI kanıtı uydurma.

# 4\. S01 görevleri ve zorunlu teslimler

# T00 — 00\_Preflight: çalışma kökü, AGENTS, gerçek araç sürümleri, GUI/CLI erişim kontrolü, izinli yollar, kaynak öncesi hash/Git durumu. Teslim: preflight.md ve kaynak bütünlük başlangıç kaydı.

T01 — 01\_Source\_Inventory: gerçek HEAD, aday commit karşılaştırması, README/LICENSE, .gitmodules, .kicad\_pro/.sch/.pcb/.dru, fp-lib-table/sym-lib-table, veri sayfası ve bağımlılık envanteri. Teslim: source-inventory.md, source-files.csv, kaynak bağlantıları. Eksik dosya NOT\_PRESENT\_AT\_REFERENCE, erişilemeyen UNKNOWN. Kaynak yoksa kullanıcıdan erişim iste.  
T02 — 02\_Schematic\_Analysis: KiCad şemasını aç; RTD girişi, referans direnç, besleme, SPI ve varsa filtre/seviye uyarlama bloklarını gerçek ref/value/pin/net ile açıkla. Teslim: schematic-analysis.md, annotated-schematic.pdf veya PNG/SVG, functional-block-diagram.svg, component-net-map.csv. Orijinal görseli de koru; açıklama katmanı kaynak CAD'i değiştirmesin.  
T03 — 03\_PCB\_Analysis: PCB'yi aç; üst/alt ve mevcut katman görünümlerini al; şema reference–footprint–pad–net ilişkilerini, track/via, Edge.Cuts ve yerleşimi incele. Teslim: pcb-analysis.md, açıklamalı PCB görselleri, schematic-pcb-map.csv. Gerçek gözlem ile tasarım gerekçesi yorumunu ayır.  
T04 — 04\_KiBot\_CI\_Analysis: mevcut config.kibot.yml ve varsa .github/workflows/ ile bağlı yapılandırmaları oku. Girdi–işlem–çıktı, tetikleyici ve bağımlılıkları açıkla; çalıştırma yok. Teslim: automation-analysis.md ve automation-workflow.svg. Dosya adı veya üretici profili varsayma.  
T05 — 05\_Manual\_Review\_Guide: T00–T04'ü birleştir. Teslim: S01-Teknik-Inceleme-Raporu.pdf, düzenlenebilir kaynak rapor, görsel/kanıt indeksi ve teknik kontrol soruları. Rapor kullanıcıya hazır inceleme sunar; KiCad kullanma veya komut yürütme zorunluluğu yüklemez. Şema/PCB görselleri okunaklı, kaynak ref/pin/net ve dosya yolları ile bağlantılı olmalıdır. Eksik görseller veya erişim sınırlamaları açıkça işaretlenir. Kaynak sonrası hash/Git kontrolü yapılır.  
T06 — 06\_Review\_Evidence: Codex teslim kanıtlarını indeksler, kullanıcı yorum ve sorularını kaydeder, gerekli açıklamaları hazırlar. Teslim: review-evidence-index.md, user-review.md, açık konular ve kapanış kararı. Kullanıcı geri bildirimi yoksa kapanış NOT\_RUN veya IN\_PROGRESS; kullanıcı onayı olmadan COMPLETE yazma. Kullanıcıdan kendi ekran görüntüsü veya manuel uygulama kanıtı zorunlu değildir.

# 5\. Teknik inceleme başlıkları ve rapor standardı

# 

# 

# 

# \| Nesne \| İncelenecek teknik bilgi \| Kanıt \|

\|---\|---\|---\|  
\| MAX31865.kicad\_sch \| Bileşen ref/value, pin, net, güç ve sensör yolu; varsa filtre ve seviye dönüştürme \| Dosya yolu \+ sembol/ref/pin/net; veri sayfası bölüm/sayfası \|  
\| MAX31865.kicad\_pcb \| Footprint/ref, pad/net, track/via, katman, Edge.Cuts ve yerleşim \| Dosya yolu \+ ref/pad/net/katman; Codex tarafından alınan gerçek görselin bağlantısı \|  
\| MAX31865.kicad\_pro/.kicad\_dru \| Mevcut proje ayarları ve tasarım kuralı \| Dosya yolu \+ ilgili anahtar/kural \|  
\| fp-lib-table / sym-lib-table \| Kütüphane yolları ve bağımlılıklar \| Dosya yolu \+ gerçek kütüphane kaydı \|  
\| config.kibot.yml / workflow \| Mevcut üretim otomasyonu; varsa preflight ve export ayarlarının anlamı \| Dosya yolu \+ YAML anahtarı/iş adımı \|

Dosya adları araştırma kaydından alınmıştır; gerçek ağaçta doğrulanmaları gerekir. Görülemeyen bir pin, katman, filtre, değer, üretici profili veya bağlantı için kesin ifade kurma. Görsel inceleme ile statik dosya incelemesini ayrı belirt. Üretici DFM onayı, fiziksel performans, ölçüm doğruluğu, EMI/EMC, gıda ve makine güvenliği iddiası yoktur.

Her görselde kaynak dosya, commit, araç/sürüm, görünüm/katman ve açıklama belirtilir. Temsili blok diyagramı gerçek KiCad ekran görüntüsü olarak sunma. Rapor sırası: yönetici özeti; kaynak kimliği; sistem bağlamı; şema; PCB; şema-PCB eşleştirme; otomasyon; teknik çıkarımlar; bilinmeyenler; kontrol soruları; kanıt indeksi. Gofret fırını bağlamı örnektir, doğrulanmış kurulum değildir.

6\. Kabul ölçütleri

# A01: gerçek kaynak kimliği, lisans ve bağımlılıklar kayıtlı; eksikler ayrılmış.

A02: Codex'in gerçek KiCad şema/PCB incelemesi, araç sürümü ve kaynak bağlantılı görseller mevcut; erişim yoksa BLOCKED, tamamlandı denmez.  
A03: fonksiyonel bloklar ve ref/pin/net/footprint eşleşmeleri kaynak kanıtıyla açıklanmış; gözlem ve yorum ayrılmış.  
A04: mevcut KiBot/CI işlevi belgelenmiş; çalıştırma ve üretim çıktısı yok.  
A05: kaynak dosyalarının önce/sonra hash ve Git durum karşılaştırması, yetkisiz değişiklik olmadığını destekliyor; kanıt eksikse doğrulandı denmez.  
A06: bütünleşik teknik inceleme raporu ve kanıt indeksi teslim edilmiş; kullanıcı değerlendirmesi kaydedilmiş ve kapanış onaylanmış.  
Başlangıçta T00–T06/A01–A06 NOT\_RUN. Bunlar S01 analiz kabulüdür; K1, elektriksel performans veya üretime hazırlık onayı değildir.

7\. Raporlama ve teslim

# Her görev: task\_id, scenario, status, reference\_commit, source\_paths, observed, inferred, unknown, evidence, tool\_version, commands\_or\_gui\_actions, source\_changes, output\_files, blocker, next\_step. Durumlar NOT\_RUN / IN\_PROGRESS / COMPLETE / BLOCKED / DEFERRED. Kaynak değişikliği boş olmalı; izinli analiz çıktıları ayrı listelenir. Tek odaklı oturum, gereksiz tekrar yok. 003-Proje Kayıtları altında teknik çıktı ve doğrulama kayıtları; 21.11.2026 Çalışma Raporları altında güncel değişim/ilerleme raporu; Drive eşitlemesi doğrulanır veya eksikliği belirtilir. S02–S06 DEFERRED. Ürün-1 K1-CANDIDATE bağımsız karar bekler.

8\. Codex başlangıç emri

# FINAL v2.2'yi esas al. Kullanıcının sağladığı yerel erişimle yalnız Ürün-1/Repo-1/S01 üzerinde çalış. Önce v2.2 görev ve yetki sözleşmesini mevcut dokümantasyon ve manifestlere işle; eski kopyaları tarihsel koru. T00–T01 ile gerçek kaynak ve KiCad erişimini doğrula. Engel yoksa T02–T05'i sırayla kendin gerçekleştir; gerçek KiCad görselleri, kaynak bağlantılı teknik analiz ve bütünleşik PDF raporunu mevcut yedi görev dizinine kaydet. Kullanıcıdan KiCad işlemi yapmasını isteme. Kaynağı değiştirme; üretim exportu, ERC/DRC, KiBot/CI, test veya simülasyon çalıştırma. S02–S06'ya geçme; ürün çekirdeği ve K1'e dokunma. T06 için kullanıcı incelemesini bekle. Son teslimde rapor yolu, kanıt indeksi, görev/kabul durumları, kaynak bütünlük kontrolü ve engelleri bildir.

9\. Kaynaklar ve revizyon kaydı

# FINAL v2.1: https\://docs.google.com/document/d/1ISOd6cL-RBu-i1uNFYsB5zzZIHv9Si8T7ZjsQCwFsV4/edit

v2.1 değişim raporu: https\://drive.google.com/open?id=1uoCBVFn1JDl7uPeENfIu4xTcvefxvqLI  
\- Repo-1 araştırması (30.11.2026): https\://docs.google.com/document/d/1F4vNmMPA05C0lJY79enC8M4yaNvmJI7q/edit  
\- Gofret bağlantılı tüketim araştırması: https\://docs.google.com/document/d/1d4IZhrOSFw5YRIg5-Q-UFhH4CFiM-vHV9Fen3h0Y55Q/edit  
\- Gofret dijitalleşme PDF'i: https\://drive.google.com/file/d/1LKJurpIh0Ouw8rs2AnmxuEpindKdRwOM/view  
\- Referans aday commit: https\://github.com/solar-cooker-UHasselt/kicad-adafruit-max31865/tree/ec28dd515b9990b123d7c3812e8ce4b4e6359162  
\- Ürün-1 resmî K1 planı (sınır referansı): https\://docs.google.com/document/d/1JdFmHQaUywV46Mu140AoAYKAwzJPz\_\_F/edit  
\- Yerini alan eski görev planı: https\://docs.google.com/document/d/17ylFdKC4DvhfaVZJ7nyfrv0ATD0as4T7/edit  
\- Yerini alan eski iş akışı: https\://docs.google.com/document/d/1Nz\_mrzEhkEtlg4BwJGF1TzWeuSy6xlx9/edit

v2.2: kullanıcı manuel uygulayıcı olmaktan çıkar; Codex araç destekli inceleme ve görsel teslim üretir. S01 kapsamı ve yedi dizin korunur. Bu rapor hazırlanırken teknik görev yürütülmedi; erişim henüz doğrulanmadı.