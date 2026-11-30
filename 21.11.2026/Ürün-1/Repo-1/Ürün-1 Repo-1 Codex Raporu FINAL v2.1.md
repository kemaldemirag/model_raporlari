# Ürün-1 / Repo-1 — Codex İş Akışı ve Görev Planlaması

Tarih: 30.11.2026 \| Revizyon: v2.1 FINAL \| Durum: görev sözleşmesi; uygulama NOT\_RUN

Bu belge v2.0 FINAL yerine geçer; v1.0 ve v2.0 tarihsel kayıt olarak korunur. Eski dosyalar tarihsel kayıt niteliğinde korunur. Önceki export, üretim ve iki temiz koşu görevleri bu revizyonda etkin değildir. NotebookLM konu planı ayrı belgedir; bu rapor onun yerine geçmez.

# 1\. Amaç ve ürün sınırı

Repo-1, gofret fırını sıcaklık ölçümü bağlamında MAX31865 referans kartı üzerinden teknik öğrenme ve uygulamalı mühendislik incelemesi için tek modüler çalışma iskeletidir. Gofret hattında bu kartın gerçekten kullanıldığı doğrulanmış değildir. Referans: solar-cooker-UHasselt/kicad-adafruit-max31865; araştırma kaydındaki aday commit ec28dd515b9990b123d7c3812e8ce4b4e6359162. Commit, lisans, bağlı kitaplıklar ve yerel araç sürümleri henüz doğrulanmadı.

Ürün-1 (PCB Release Evidence Gate) kartın üretim paketi denetimine yönelik ayrı ürün çekirdeğidir. FabGate denetim motoru, TraceWing kanıt/izlenebilirlik katmanıdır. Repo-1 bir uygulama ve öğrenme alanıdır; ürün çekirdeği değildir. S02 doğrudan ürün bağlamı sağlar; S01, S03–S06 hazırlık veya kullanım bağlamıdır. Mevcut resmî K1 planı, sentetik fixture'lar ve K1 sonrası AnyShake Explorer harici holdout sırası korunur. Repo-1 incelemesi K1 geçişi veya ürünün ticari/elektriksel başarısı olarak sunulamaz.

Aktif tek kapsam (WIP=1): S01 — mevcut MAX31865 şematik ve PCB tasarımının salt okunur incelenmesi ve manuel uygulama rehberliği. Başarı, yeni bir kart üretmek veya referans kartı yeniden çizmek değil; mevcut tasarımı kaynaklarla açıklamak ve kullanıcının inceleme yapabilmesini sağlamaktır.

# 2\. Dokümantasyon ve uygulama iskeletlerinin ayrılması

Kullanıcının 30.11.2026 onayı: Proje Dokümantasyonu S01–S06'yı kapsar; Proje Çıktıları yalnız S01 uygulama teslimlerini içerir. WIP=1 korunur. Bu revizyon v2.0'ın sekiz dizinli ortak çıktı iskeletini geçersiz kılar; diğer teknik sınırlar korunur.

Dokümantasyon kökü: 001-Kayıt Notları ve Dokümantasyon/002-Proje Dokümantasyonu/Repo-1-MAX31865/  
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
05\_Manual\_Review\_Guide — T05: manuel rehber ve alıştırmalar.  
06\_Review\_Evidence — T06: kullanıcı kanıtı, gözlem ve açık sorular.  
Kök dosyaları: README.md, AGENTS.md, PROJECT-MANIFEST.json, s01-status.json, .gitignore. Kaynak rapor ve SOURCE.json kayıpsız biçimde dokümantasyon kaynak alanına veya T01 ile ilişkili kaynak kaydına taşınır; eski göreli bağlantılar güncellenir. Manuel şablon T06 alanına alınır. Teknik kaynak CAD dosyaları değiştirilmez.

S01 teknik başlıkları: MAX31865 mimarisi; PT100/RTD bağlantıları; referans direnç; besleme/filtreleme; SPI; pin/net; footprint/pad; katman/Edge.Cuts; KiCad kütüphaneleri; KiBot/CI. NotebookLM ayrı konu planı bu başlıklara bağlanabilir.

# 2A. Codex yapılandırma emri (teknik yürütme değil)

Önce mevcut AGENTS.md, dosya ağacı, manifest, NEXT-TASKS.md ve DECISIONS.md kayıtlarını oku. Yalnız Repo-1 dokümantasyon ve çıktı iskeletini yukarıdaki yapıya uyumlu hale getir. Mevcut içerikleri koru; eski boş S02–S06 çıktı dizinlerini kaldırmadan önce boş olduklarını doğrula, dolu veya belirsiz dizinlerde dur ve raporla. Eski raporları tarihsel olarak koru. Bağlantıları, durum kaydını, kök manifesti ve görev/karar kayıtlarını yeni yollara göre güncelle; 003-Proje Kayıtları altında değişiklik envanteri ve doğrulama kaydı oluştur. Çalışma Raporları için yeni değişim raporu hazırla. Ürün çekirdeği pcb-release-package-review ve K1 kayıtlarına dokunma. T00–T06/A01–A06 NOT\_RUN, S02–S06 DEFERRED kalır. Bu yetki yalnız iskelet ve dokümantasyon düzenlemesidir; teknik görev yürütme yetkisi değildir. Sonuçta önce/sonra ağaç, taşınan dosyalar, bağlantı kontrolü, engeller ve değişmeyen kapsamı bildir. Yerel çalışma alanı erişilemiyorsa BLOCKED bildir.

# 3\. Codex çalışma yetkisi

İzinli: mevcut AGENTS.md ve talimatları okumak; yerel repo/dosya envanteri; mevcut kaynakları, yapılandırmaları ve veri sayfasını incelemek; kaynak gösteren teknik açıklamalar ve manuel uygulama rehberi hazırlamak; kullanıcı tarafından sağlanmış ekran görüntülerini ve mevcut sonuçları yorumlamak. Salt okunur metaveri/okuma işlemleri (ör. git status \--short, git rev-parse HEAD, git ls-tree \--name-only HEAD, git submodule status, dosya metni okuma) izinli mevcut kök içinde yapılabilir. KiCad/KiBot kurulum veya sürüm bilgisi yalnız mevcut envanterden/salt okunur sorgulardan belirlenir. Rapor çıktılarını sohbetten sun; bölüm 2A'daki iskelet düzenlemesi açıkça yetkilidir. Teknik görev çıktıları için ayrıca kullanıcı talimatı gerekir.

Yasak: yeni PCB, şema, footprint, firmware, PLC kodu, matematik/simülasyon uygulaması, Gerber/drill/BOM/CPL veya üretim paketi üretmek; KiCad ERC/DRC, export, KiBot, CI, test, simülasyon veya otomatik düzeltme koşuları başlatmak; kaynak dosyaları değiştirmek, kurulum yapmak, klon/fetch/checkout/reset/clean/stash, alt modül güncellemek, yeni repo oluşturmak, GitHub push/PR/release veya fiziksel sipariş vermek. Bu belge herhangi bir üretim izni sağlamaz. Araç/erişim eksikse BLOCKED bildir; yükleme veya çalışma ortamı onarımı başlatma. Mevcut AGENTS.md ile çatışma varsa dur ve kullanıcıya bildir. Kullanıcının manuel uygulamasına yönelik adımlar anlatılabilir; çalıştırıldığı ileri sürülemez.

# 4\. Aktif S01 görev zinciri (T00–T06)

\| ID \| Codex görevi \| Girdi \| Beklenen analiz çıktısı / kabul \|  
\|---\|---\|---\|---\|  
\| T00 \| Çalışma alanı ve sınır kontrolü \| Mevcut proje kökü, AGENTS.md, Git durumu, araç envanteri \| Kök, geçerli kurallar, izinli yollar, varsa araç sürümleri; eksik/çatışma açıkça yazılır. \|  
\| T01 \| Kaynak envanteri \| README, LICENSE, aday commit, .gitmodules, .kicad\_pro/.sch/.pcb/.dru, fp-lib-table, sym-lib-table \| Gerçek HEAD ile aday commit karşılaştırması; dosya varlığı, rolü, lisans/bağımlılık; MISSING/UNKNOWN ayrı. \|  
\| T02 \| Fonksiyonel blok ve bileşen analizi \| Gerçek .kicad\_sch, erişilebilen MAX31865 üretici veri sayfası \| Kaynak referanslı blok haritası: RTD girişi, referans ölçümü, besleme, SPI ve varsa filtreleme/lojik uyarlama; gerçek bileşen değerleri ve pinler. \|  
\| T03 \| Şematik–PCB eşleştirmesi \| Gerçek .kicad\_sch ve .kicad\_pcb, varsa .kicad\_dru \| Sembol/reference–footprint–pad–net eşleştirmesi; kaynakta görülen katman ve kart sınırı; tasarım gerekçesi ile gözlem ayrılır. \|  
\| T04 \| Mevcut otomasyonun okunması \| config.kibot.yml, varsa .github/workflows/, bağlı yapılandırma \| Yalnız mevcut komutların/ayarların girdi–işlem–çıktı açıklaması; dosya üretilmez ve komut çalıştırılmaz. Üretici profili bilinmiyorsa UNKNOWN. \|  
\| T05 \| Manuel KiCad inceleme rehberi ve alıştırmaları \| T01–T04 bulguları \| Kullanıcının projeyi değiştirmeden açması/incelemesi, şemada sinyal takibi, PCB'de reference/net/katman bulması için kısa adımlar ve kontrol soruları; dönüştürme/kaydetme önerilmez. \|  
\| T06 \| Kullanıcının manuel inceleme sonuçlarını değerlendirme \| Kullanıcının sunduğu ekran görüntüsü/not/çıktı \| Gözlenen bulgular, açık sorular, kanıt eksikleri ve bir sonraki manuel adım. Veri gelmediyse NOT\_RUN; otomatik test/ikinci koşu yok. \|

Başlangıçta T00–T01 ile sınırlı kal. Kullanıcı kaynağı ve aktif oturumu doğruladıktan sonra T02–T05'e sırayla ilerle. T06 kullanıcı kanıtı geldikten sonra yapılır. Eksik veri durumunda sonraki bağımlı görev için BLOCKED kullan; tahmin ile doldurma.

# 5\. S01 teknik inceleme tablosu

\| Nesne \| İncelenecek teknik bilgi \| Kanıt \|  
\|---\|---\|---\|  
\| MAX31865.kicad\_sch \| Bileşen ref/value, pin, net, güç ve sensör yolu; varsa filtre ve seviye dönüştürme \| Dosya yolu \+ sembol/ref/pin/net; veri sayfası bölüm/sayfası \|  
\| MAX31865.kicad\_pcb \| Footprint/ref, pad/net, track/via, katman, Edge.Cuts ve yerleşim \| Dosya yolu \+ ref/pad/net/katman; kullanıcı görseli varsa bağlantı \|  
\| MAX31865.kicad\_pro/.kicad\_dru \| Mevcut proje ayarları ve tasarım kuralı \| Dosya yolu \+ ilgili anahtar/kural \|  
\| fp-lib-table / sym-lib-table \| Kütüphane yolları ve bağımlılıklar \| Dosya yolu \+ gerçek kütüphane kaydı \|  
\| config.kibot.yml / workflow \| Mevcut üretim otomasyonu; varsa preflight ve export ayarlarının anlamı \| Dosya yolu \+ YAML anahtarı/iş adımı \|

Dosya adları araştırma kaydından alınmıştır; gerçek ağaçta doğrulanmaları gerekir. Görülemeyen bir pin, katman, filtre, değer, üretici profili veya bağlantı için kesin ifade kurma. Görsel inceleme ile statik dosya incelemesini ayrı belirt. Üretici DFM onayı, fiziksel performans, ölçüm doğruluğu, EMI/EMC, gıda ve makine güvenliği iddiası yoktur.

# 6\. S01 analiz kabul ölçütleri (A01–A06, v2.0'dan değişmeden devralındı)

\- A01: Kaynak kimliği, lisans ve bağımlılık envanteri gerçek dosyalara dayanıyor veya eksikler açıkça kayıtlı.  
\- A02: Şematik ve PCB inceleme adımları belirli dosya ve araçla eşleştirilmiş; kullanıcının gerçekten açtığı ancak kullanıcı kanıtıyla kaydedilir.  
\- A03: Fonksiyonel bloklar, ref/pin/net/footprint ilişkileri kaynaklarla açıklanmış; yorum ve bilinmeyenler işaretlenmiş.  
\- A04: Mevcut KiBot/CI yapılandırmasının işlevi açıklanmış; çalıştırma ve üretim çıktısı yok.  
\- A05: Referans üzerinde hiçbir yetkisiz değişiklik yapılmamış; varsa mevcut salt okunur Git durum kayıtları veya hash kanıtı belirtilmiş; kanıt yoksa doğrulandı denmemiş.  
\- A06: Manuel uygulama rehberi teslim edilmiş; kullanıcı kanıtına dayalı değerlendirme tamamlanmış ve kullanıcı analiz kapanışını onaylamış.

Başlangıç: A01–A06 NOT\_RUN. Bunlar analiz kabul ölçütleridir; K1, elektriksel tasarım doğrulaması veya üretime hazırlık onayı değildir. Eski A04 üretim çıktısı ve A05 iki temiz koşu şartları bu revizyonda kaldırılmıştır.

# 7\. Görev raporlama sözleşmesi

Her görev için kısa kayıt: task\_id, scenario, status, reference\_commit, source\_paths, observed, inferred, unknown, evidence, changed\_files, blocker, next\_manual\_step. Durumlar NOT\_RUN / IN\_PROGRESS / COMPLETE / BLOCKED / DEFERRED; COMPLETE yalnız belgelenen analiz teslimini ifade eder. changed\_files salt okunur görevlerde boş olmalıdır; beklenmeyen değişiklikte dur ve raporla. Yapılmamış deney, komut veya doğrulama için sonuç yazma. Görev başına gereksiz çoklu ajan ve tekrar tarama yerine tek oturumda odaklı inceleme yap.

# 8\. Codex başlangıç emri (doğrudan kullanılabilir)

\> Ürün-1 / Repo-1 Codex İş Akışı ve Görev Planlaması v2.1 FINAL belgesini esas al. Sadece S01/T00–T01 salt okunur incelemesini yap. Mevcut standart çalışma alanını, AGENTS.md kurallarını ve gerçek referans repo ağacını kontrol et. MAX31865 referans commit'ini, lisansı, kütüphane bağımlılıklarını ve ilgili şema/PCB/config dosyalarını kaynak yollarıyla envanterle. Kaynağı değiştirme, yeni repo veya klasör oluşturma, kurulum, klon/fetch, üretim dosyası, kod, ERC/DRC, KiBot, CI, test veya simülasyon çalıştırma. Dosya ya da erişim yoksa BLOCKED bildir. İlk cevapta yalnız T00/T01 bulgularını, açık engelleri ve T02 için ihtiyaç duyulan dosyaları ver; kullanıcı devam talimatı vermeden T02–T06 veya S02–S06'ya geçme. Ürün-1 K1 planını değiştirme.

# 9\. Kaynaklar ve revizyon kaydı

\- Repo-1 araştırması (30.11.2026): https\://docs.google.com/document/d/1F4vNmMPA05C0lJY79enC8M4yaNvmJI7q/edit  
\- Gofret bağlantılı tüketim araştırması: https\://docs.google.com/document/d/1d4IZhrOSFw5YRIg5-Q-UFhH4CFiM-vHV9Fen3h0Y55Q/edit  
\- Gofret dijitalleşme PDF'i: https\://drive.google.com/file/d/1LKJurpIh0Ouw8rs2AnmxuEpindKdRwOM/view  
\- Referans aday commit: https\://github.com/solar-cooker-UHasselt/kicad-adafruit-max31865/tree/ec28dd515b9990b123d7c3812e8ce4b4e6359162  
\- Ürün-1 resmî K1 planı (sınır referansı): https\://docs.google.com/document/d/1JdFmHQaUywV46Mu140AoAYKAwzJPz\_\_F/edit  
\- Yerini alan eski görev planı: https\://docs.google.com/document/d/17ylFdKC4DvhfaVZJ7nyfrv0ATD0as4T7/edit  
\- Yerini alan eski iş akışı: https\://docs.google.com/document/d/1Nz\_mrzEhkEtlg4BwJGF1TzWeuSy6xlx9/edit

Revizyon kararı: Altı senaryoyu dokümantasyonda tut; çıktı iskeletini yalnız S01 T00–T06 ile sınırla. v2.0 teknik yasakları ve kabul ölçütleri korunur. Bu belge oluşturulurken teknik repo komutları, tasarım, üretim veya test yürütülmedi. S02–S06 için yeni yetki verilmedi. Kaynak revizyonu ve gerçek kart dosyaları Codex T01 incelemesinde doğrulanacak.  
