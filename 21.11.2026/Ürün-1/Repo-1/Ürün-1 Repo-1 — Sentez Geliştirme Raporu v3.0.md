# ÜRÜN-1 / REPO-1

## Sentez Geliştirme Raporu — v3.0

01.12.2026 \| S01 ACTIVE \| Teknik yürütme NOT\_RUN \| Codex uygulayıcı; kullanıcı ve ChatGPT denetleyici

# 01\. Yürütme sözleşmesi

Bu belge tek uygulama referansı olarak kullanılmak üzere hazırlanmış onay adayıdır. Eski Model Raporları tarihsel arşivdir; Codex bunları yeniden sentezlemez. Amaç somut teknik ve görsel teslimlerdir.

# 02\. Ürün ve proje kimliği

Ürün-1 PCB Release Evidence Gate: FabGate denetim motoru, TraceWing kanıt ve izlenebilirlik katmanı. Repo-1 MAX31865 Engineering Study, ürün çekirdeği değil uygulama ve öğrenme alanıdır. S02 üretim paketi doğrulamasıyla ilişkilidir. K1 planı bağımsızdır ve değiştirilmez.

# 03\. Sistem mimarisi

L0 gofret üretim hattı; L1 ısıl pişirme; L2 sıcaklık ölçüm ve kontrol; L3 RTD ölçüm elektroniği; L4 elektronik bileşenler.  
PT100 → MAX31865 → SPI → MCU → endüstriyel haberleşme → PLC → güç kontrolü → ısıl proses. Repo-1 yalnız ölçüm elektroniğini temsil eder. Gerçek fırında kullanımı doğrulanmamıştır; MCU, PLC ve güç kontrolü kartın parçası değildir.

# 04\. Referans kaynaklar

https\://github.com/solar-cooker-UHasselt/kicad-adafruit-max31865  
Aday commit: ec28dd515b9990b123d7c3812e8ce4b4e6359162  
https\://www\.analog.com/media/en/technical-documentation/data-sheets/max31865.pdf  
https\://github.com/adafruit/Adafruit-MAX31865-PCB  
UHasselt Adafruit tasarımının KiCad uyarlamasıdır; bağımsız iki tasarım sayılmaz.  
Karşılaştırma adayları:  
https\://github.com/hallard/MAX31865-Breakout  
https\://www\.ti.com/tool/TIDA-00018  
https\://www\.ti.com/tool/TIDA-00550  
https\://literature.rockwellautomation.com/idc/groups/literature/documents/um/1769-um005\_-en-p.pdf  
Bu adayların tüm kaynakları ve uyumluluğu doğrulanmamıştır.

# 05\. Teknik başlangıç verileri

Önceki kaynak incelemesinden alınan verileri gerçek yerel kaynakla karşılaştır.  
MAX31865, 15 bit RTD dönüşümü, 430 Ω RREF, 2/3/4 telli RTD, SPI, MIC5225 regülatör, 1N4148 arayüz diyotları.  
Nominal kart sınırı 25,4 × 27,94 mm; kalınlık 1,6 mm. R1 430 Ω 0805; U1 MAX31865ATP+; U2 MIC5225 SOT-23-5; D1–D3 1N4148 SOD-323; J1 sekiz pinli dijital arayüz; J2 dört pinli RTD terminali.  
Edge.Cuts kart sınırıdır; F.CrtYd değildir. Eski 46 × 25 mm iddiasını kullanma.  
J1 pin/net: 1 /DRDY; 2 /CS\_5V; 3 /SDI\_5V; 4 /SDO; 5 /SCLK\_5V; 6 VDD; 7 GND; 8 VIN.  
J2 RTD ölçüm yoludur; J1 ile karıştırma.  
R\_RTD \= ADC\_code × R\_REF / 32768\.  
400 Ω: ideal 12,207 mΩ; 430 Ω: ideal 13,123 mΩ. 430 Ω nominal aralığı genişletir, çözünürlüğü %7,5 kabalaştırır. Teorik değerler gerçek doğruluk değildir. Sensör, kablo, referans toleransı, kendi kendine ısınma, ADC ve kalibrasyon hatalarını ayır.  
Açık konular: 430 Ω özgün seçim gerekçesi, bağımsız tasarım karşılaştırması, şema–PCB eşleşmeleri, PDF/commit kökeni, EMC/izolasyon/montaj.

# 06\. Senaryolar

S01 ECAD Analysis ACTIVE; S02 Manufacturing Verification, S03 Mathematical Model, S04 Hardware Design, S05 Process Control, S06 System Simulation DEFERRED. Altısı dokümantasyonda, yalnız S01 teknik çıktılarda.

# 07\. Çalışma alanı

Model Raporları: 21.11.2026 Model Raporları / Ürün-1 / Repo-1 (kaynak belgeler).  
Projelerim: yetkili uygulama alanı.  
21.11.2026 Çalışma Raporları: gerçekleşen işlerin takibi.  
Yerel belgelerin, repo ve çıktıların mevcut olduğunu varsayma. Gerçek durumu kontrol et.  
Hedef dokümantasyon kökü: 001-Kayıt Notları ve Dokümantasyon/002-Proje Dokümantasyonu/Repo-1-MAX31865/  
Kök README.md, KAYNAKLAR.md. Her senaryo README.md, TECHNICAL-TOPICS.md, WORKFLOW.md, TASK-PLAN.md, REFERENCES.md, ACCEPTANCE.md.  
Hedef çıktı kökü: 002-Proje Çıktıları/repo-1-max31865-study/  
00\_Preflight; 01\_Source\_Inventory; 02\_Schematic\_Analysis; 03\_PCB\_Analysis; 04\_KiBot\_CI\_Analysis; 05\_Manual\_Review\_Guide; 06\_Review\_Evidence.  
Kök README.md, AGENTS.md, PROJECT-MANIFEST.json, s01-status.json, .gitignore. Mevcut dosyaları doğrulamadan silme/üzerine yazma. Yetkili kökte eksik iskeleti oluştur.

# 08\. Araçlar

KiCad GUI, CLI (sürüm ve izinli inceleme görselleri), Python/statik ayrıştırma, salt okunur Git, SVG/PDF araçları. KiBot ve CI yalnız statik inceleme. MATLAB, Simulink, ngspice, FreeCAD, PLC ve firmware sonraki senaryo adaylarıdır. Kurulum veya sistem değişikliği yok.

# 09\. Görevler

T00: yetkili kök, AGENTS.md, araç sürümleri, erişim, başlangıç SHA-256 ve Git durumu. Teslim preflight.md ve bütünlük kaydı.  
T01: gerçek HEAD/aday commit karşılaştırması; README, LICENSE, şema, PCB, proje ayarları, kütüphaneler, otomasyon ve bağımlılık envanteri. Teslim source-inventory.md, source-files.csv. T00–T01 tamamlanmadan bağımlı görev yok.  
T02: gerçek şematik; RTD, referans, besleme, SPI, seviye uyarlaması; ref/pin/net. Orijinali koru, açıklamaları ayrı katmanda üret. Teslim schematic-analysis.md, annotated-schematic.pdf veya SVG/PNG, functional-block-diagram.svg, component-net-map.csv.  
T03: gerçek PCB üst/alt ve katman görselleri; Edge.Cuts, footprint, pad, net, track, via; şema–PCB eşleşmesi. Teslim pcb-analysis.md, açıklamalı görseller, schematic-pcb-map.csv.  
T04: mevcut KiBot/CI tetikleyicileri, girdileri, çıktıları, bağımlılıkları ve yeniden kullanılan iş akışları. Eksik config varsayma; çalıştırma yok. Teslim automation-analysis.md, automation-workflow.svg.  
T05: genel sistem→ölçüm alt sistemi→şema blokları→PCB karşılıkları; CAD→otomasyon ilişkileri. Sistem gereksinim boşlukları, teorik RREF karşılaştırması, hata kaynakları, manuel inceleme adımları ve soruları. Yeni araştırma, tasarım veya simülasyon yok. Teslim S01-Teknik-Inceleme-Raporu.pdf, düzenlenebilir kaynak, system-integration-diagram.svg, kanıt indeksi, kullanıcı soruları, bitiş bütünlük kaydı.  
T06: kullanıcı ve ChatGPT incelemesi; review-evidence-index.md, user-review.md, açık konular ve hedefli düzeltmeler. Kullanıcı onayı olmadan kapanış yok.

# 10\. Verimlilik

Tek odaklı oturum; T00–T01 sonrası engel yoksa T02–T05 sırasıyla yürüt (bu geçiş v3.0 onayıyla yetkilendirilir). Eski arşivi tarama. Tek ayrıştırma, göreli bağlantılar, yalnız gerekli GUI. Durum kaydı ile devam et; tamamlanan görevleri tekrarlama. Engellenen bağımlılıkları belirt.

# 11\. Yetki

İzinli: yetkili kök inceleme, S01 iskeleti, salt okunur CAD analizi, inceleme görselleri, SVG/CSV/Markdown/PDF raporlar.  
Yasak: kaynak CAD değişikliği, yeni şema/PCB/footprint/firmware, ERC/DRC, KiBot/CI, test/simülasyon, Gerber/drill/BOM/CPL üretim paketi, kurulum, klon/fetch/checkout/reset/clean/stash, yeni bağımsız repo, push/PR/release, S02–S06 uygulaması, FabGate/TraceWing/K1 değişikliği. Erişim eksikse BLOCKED.

# 12\. Kabul

A01 kaynak kimliği/lisans/bağımlılıklar; A02 gerçek KiCad incelemesi ve kaynak bağlantılı görseller; A03 şema/PCB/pin/net/footprint; A04 statik otomasyon; A05 önce/sonra kaynak bütünlüğü; A06 bütünleşik rapor, manuel rehber, kullanıcı incelemesi ve kapanış onayı. Elektriksel performans, üretim uygunluğu veya K1 kabulü değildir.

# 13\. Raporlama

task\_id, scenario, status, reference\_commit, source\_paths, observed, inferred, unknown, evidence, tool\_version, commands\_or\_gui\_actions, source\_changes, output\_files, blocker, next\_step.  
NOT\_RUN / IN\_PROGRESS / COMPLETE / BLOCKED / DEFERRED. Tek durum kaydı s01-status.json. 003-Proje Kayıtları ve 21.11.2026 Çalışma Raporları güncellenir; Drive eşitlemesi doğrulanır veya engel bildirilir.

# 14\. Başlangıç emri

Bu belgeyi tek uygulama referansı olarak kullan. Yetkili Projelerim alanını incele; yerel belgeleri varsayma. T00–T01 doğrulaması ardından yetki ve engel durumuna göre T02–T05. Araştırma geçmişini yeniden sentezleme. Son teslim görev durumları, dosya yolları, bütünleşik rapor, kanıt indeksi, bütünlük ve engeller. T06 kullanıcı incelemesini bekle.

Revizyon notu: v3.0 onay adayı; eski Markdown raporları ve PDF bu turda bütünüyle yeniden okunmadı. Teknik uygulama yapılmadı. Bu dosya sohbet raporunun yoğunlaştırılmış aktarımıdır; v2.2'deki yetkilerle çatışma varsa dur ve kullanıcıya bildir.