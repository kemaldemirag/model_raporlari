# Ürün-1 / Repo-1 / S01 — İş Akışı Raporu

**Tarih:** 30.11.2026  
**Revizyon:** v1.0 — uygulama planı  
**Durum:** NOT_RUN · önerilen kapsam; teknik kabul yapılmadı

## 1. Amaç ve kapsam sözleşmesi

S01, MAX31865 tek kanallı RTD ölçüm kartının mevcut KiCad kaynaklarından dijital olarak yeniden üretilebildiğini gösterecek bir mühendislik çalışmasıdır. Hedef, orijinal şema ve PCB'yi anlamak, açılabilir bir çalışma kopyası elde etmek ve seçilen üretici profiline uygun üretim dosyalarını yeniden oluşturabilmektir. İlk teslim yeni bir kart tasarımı değil, kaynakları ve çıktıları izlenebilir referans tasarım paketidir.

| Parametre | S01 sınırı |
|---|---|
| Referans | solar-cooker-UHasselt/kicad-adafruit-max31865 |
| Aday kaynak commit'i | ec28dd515b9990b123d7c3812e8ce4b4e6359162; yerelde doğrulanacak |
| Ölçüm nesnesi | Tek MAX31865/RTD arayüz kartı; PT100 kullanım bağlamı |
| Yazılım | KiCad 10'un yerelde doğrulanmış sabit patch sürümü; varsa uyumlu KiBot |
| Üretici | Tek profil; JLCPCB veya Eurocircuits arasından mevcut repo ayarları ve kullanıcı tercihiyle belirlenecek |
| Teslim | Şema, PCB, kaynak envanteri, üretim dosyaları, görsel inceleme ve tekrar yönergesi |
| Hariç | S02 FabGate/TraceWing geliştirme ve kusur enjeksiyonu; S03 matematiksel model; S04 yeni MCU/çok kanallı kart; PLC, PID, SCADA, dijital ikiz; fiziksel imalat ve kalibrasyon |

Referans kartın v1.1 revizyonunun sipariş edilmediği raporlanmıştır. Dijital yeniden üretim, fiziksel işlev veya endüstriyel uygunluk kanıtı değildir. Bağımsız şema/PCB çizimi ilk kapsamın zorunlu teslimi değildir; kullanıcı öğrenme amacıyla ayrı kopyada yapabilir. Kaynak revizyonu, lisans ve üretici profili kesinleşmeden sürüm kabulü yapılmaz.

## 2. Kaynaklar ve araç rolleri

- [Repo-1 araştırma kayıtları](https://drive.google.com/drive/folders/1BOP-CqK0CQluvxF46V621YjvOiaCSySv)
- [30.11.2026 Gofret hattı için üretilebilecek repo araştırması](https://docs.google.com/document/d/1F4vNmMPA05C0lJY79enC8M4yaNvmJI7q/edit): MAX31865 aday commit'i, tek kanal ve fiziksel doğrulama sınırı.
- [Gofret hattı dijitalleşmesi, donanım mimarisi ve fabrika proses özeti](https://drive.google.com/file/d/1LKJurpIh0Ouw8rs2AnmxuEpindKdRwOM/view): donanım bağlamı ve v1.1 riski.
- [26.11.2026 Bağlantılı tüketim araştırması](https://docs.google.com/document/d/1d4IZhrOSFw5YRIg5-Q-UFhH4CFiM-vHV9Fen3h0Y55Q/edit): WF-01 sıcaklık arayüzü ve beklenen KiCad dosyaları.
- [Aday sabit MAX31865 kaynak ağacı](https://github.com/solar-cooker-UHasselt/kicad-adafruit-max31865/tree/ec28dd515b9990b123d7c3812e8ce4b4e6359162), [KiCad 10 CLI](https://docs.kicad.org/10.0/en/cli/cli.html), [KiBot](https://github.com/INTI-CMNB/KiBot), [kicad-ci](https://github.com/solar-cooker-UHasselt/kicad-ci).

Repo-2 (kicad-ci) ve Repo-3 (KiBot) yardımcı referanslardır; S01 sırasında bağımsız geliştirme kapsamlarına girmez. `config.kibot.yml`, varsa iş akışı ve alt modüller gerçek commit üzerinden okunmalıdır. Kaynak lisansı raporda CC BY-SA 4.0 olarak belirtilmiştir; gerçek LICENSE ve bileşen koşulları doğrulanmadan dağıtım yapılmaz.

## 3. İş akışı ve teslim kapıları

**Kaynak → envanter → KiCad açılışı → şema/PCB inceleme → üretim profili → dışa aktarım → görsel inceleme → yeniden çalışma kaydı**

| Aşama | İşlem ve sorumluluk | Beklenen kanıt / kapı |
|---|---|---|
| WF01 | Codex: mevcut çalışma alanı ve Git durumu, kaynak commit, lisans, alt modüller ve kitaplıkları envanterle. | G0: kimlik ve kapsam doğrulandı; eksik varsa BLOCKED. |
| WF02 | Kullanıcı: KiCad projesini çalışma kopyasında aç; Codex: açılış/bağımlılık kontrol listesini hazırla. | G1: .kicad_pro, .kicad_sch ve .kicad_pcb açılıyor; eksik kitaplık ve dönüşüm kayıtları mevcut. |
| WF03 | Kullanıcı: şema blokları, pin/net ilişkileri, PCB footprint ve kart sınırını incele. | G2A: blok diyagramı, açıklamalı ekran görüntüleri, bileşen ve net envanteri. |
| WF04 | Codex: araç sürümleri, üretici profili, mevcut KiBot yapılandırması ve export komutlarını belgele; kullanıcı profili onaylar. | G2B: tek profil, katmanlar, delik tipi, BOM/CPL alanları, çıktı yolları belli. |
| WF05 | Kullanıcı/Codex (yetkili yürütme): çalışma kopyasından ERC/DRC kayıtları ve üretim çıktıları oluştur. | G3A: gerçek exit code, log ve çıktı manifesti; bilinmeyen/eksik dosyalar raporlandı. |
| WF06 | Kullanıcı: GerbView ile katman, kart sınırı ve delikleri incele; BOM/CPL'yi aç. Codex: iki temiz koşu ve hash/diff kayıtlarını derle. | G3B: dosyalar okunuyor; kaynak değişmedi; tekrar sonuçları açıklanabilir; kullanıcı kabulü. |

ERC/DRC bulguları S01'de kaynak tasarımın başlangıç durumunu belgelemek içindir. S02'nin tüm K1 kurallarını uygulamak veya hataları sessizce düzeltmek değildir. Mevcut kusurlar açıkça kayda alınır; temiz üretim paketi iddiası yapılmaz.

## 4. Uygulama çıktıları

Standart yerel çalışma alanının mevcut adları ve repo yerleşim kuralları korunur. Aşağıdaki dosyalar yalnız ilgili proje içinde uygun mevcut dizinlere yerleştirilir; yeni paralel proje kökü açılmaz.

| Mevcut standart bölüm | S01 için önerilen içerik |
|---|---|
| 001-Kayıt Notları ve Dokümantasyon | S01 kapsamı, kaynak envanteri, devre açıklaması, üretim profili, reproduce.md |
| 002-Proje Çıktıları | Orijinalden ayrı çalışma kopyası (mevcut yerleşim kuralı izin veriyorsa); Gerber, drill, BOM, CPL; isteğe bağlı PDF/STEP |
| 003-Proje Kayıtları | Gerçek ERC/DRC logları, ekran görüntüleri, komut kayıtları, önce/sonra SHA-256, çıktı manifesti, fark ve kabul kaydı |

Kök README.md ve PROJECT-MANIFEST.json varsa korunur ve değişiklik ancak ilgili proje sınırında, yetki ile yapılır. Dosya adları ve göreli yollar önce envanterden doğrulanır. Orijinal kaynaklar silinmez, üzerine yazılmaz; GitHub'a push/PR/release yapılmaz.

## 5. S01 kabul ölçütleri

| ID | Ölçüt | Başlangıç durumu |
|---|---|---|
| A01 | Aday commit, kaynak ağaç kimliği, lisans ve bağlı kitaplık/alt modül bilgileri kaydedilmiş. | NOT_RUN |
| A02 | Şema ve PCB, belirlenen KiCad sürümünde çalışma kopyasında açılmış; dönüşüm ve eksikler kaydedilmiş. | NOT_RUN |
| A03 | Şema blokları ve PCB karşılıkları kaynak referanslarıyla açıklanmış; kullanıcı görsel incelemesi kaydedilmiş. | NOT_RUN |
| A04 | Tek üretici profiliyle tanımlanan Gerber, drill, BOM ve CPL çıktıları mevcut, sıfır bayt değil ve okunabilir; uygulanmayan roller gerekçeli. | NOT_RUN |
| A05 | Kaynak dosyaları hash karşılaştırmasıyla korunmuş; iki temiz çıktı koşusunun farkları açıklanmış. | NOT_RUN |
| A06 | Komut/sürüm/çıktı yolları ve gözlenen sonuçlar ile tekrar yönergesi mevcut; kullanıcı S01 dijital teslimini onaylamış. | NOT_RUN |

S01 kabulü, Ürün-1'in resmî K1 kabulü değildir. KiCad 9.0.2 önceki ön deneyleri KiCad 10 tekrarının yerine geçmez. AnyShake Explorer bağımsız K2 holdout olarak korunur; bu çalışmada kullanılmaz.

## 6. Karar ve uygulama sınırı

Bu rapor görev planıdır; repo klonlanmadı, tasarım açılmadı, dosya üretilmedi, test koşulmadı. Kaynak commit ve lisans bilgisi araştırma kaydından alınmıştır; yerel doğrulama gerekir. Mevcut üretici profili, KiCad/KiBot patch sürümü ve bağımlılıklar keşif sırasında kesinleşecektir. Fiziksel üretim, elektriksel doğruluk, EMC, makine güvenliği ve gıda güvenliği hakkında kabul iddiası yoktur.
