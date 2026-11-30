# Ürün-1 | Gofret Üretim Hattı — Repo ve Kritik Dosya Yolları Doğrulama Raporu

**Tarih: 29.11.2026  |  Kapsam:** Konveyör, sensör, motor geri bildirimi/arızası, kesim-istifleme ve OSOlogic ile olası veri arayüzü.

## 1. Yönetici özeti

En güçlü ilk simülasyon omurgası Open Industry Project (OIP): konveyör sürüş modeli, fotoelektrik varlık algılama, motor arızası senaryosu ve altı eksenli robot/istifleme örneği kaynak dosyalarından incelendi. OSOlogic/platform ise ayrı bir kontrol/veri arayüzü deneyi için adaydır: MCU çekirdeğinin host üzerinde derlenmesi ve test edilmesi için Makefile hedefleri vardır; sandbox tarafı REST ve isteğe bağlı OPC UA tag arayüzleri sunar. OIP ile OSOlogic arasında çalışan, uçtan uca doğrulanmış doğrudan entegrasyon bulunamadı. Bu nedenle bağlantı şimdilik tasarım önerisidir, test edilmiş özellik olarak sunulmamalıdır.

## 2. Referans repolar ve önerilen roller

| Repo | Rol | Bulgu / sınır |
| --- | --- | --- |
| Open-Industry-Project/Open-Industry-Project | Ana simülasyon/plant adayı | Konveyör, fotoeye, renk sensörü, motor fault testleri, robot ve paletleme iş akışları. MIT lisansı repo metadata/README üzerinden ayrıca kontrol edilmeli. |
| OSOlogic/platform | İkincil kontrol ve veri arayüzü adayı | Portable C99 core host build/test; sandbox REST ve asyncua mevcutsa OPC UA. Lisans kapsamı AGPL-3.0-or-later olarak dosyalarda belirtiliyor; bileşen bazında kontrol edilmeli. |
| ricolazzami/decodelabs-conveyor-sorter | Karşılaştırmalı PLC sorter örneği | OpenPLC Runtime v4, Structured Text, FUXA/Modbus TCP ve fotosel/itici mantığı. README bunu simülasyon olarak tanımlar; fiziksel donanımda denenmiş değildir. 34 senaryonun 33 pass, 1 blocked, 0 fail raporu “tamamı geçti” anlamına gelmez. |

## 3. Kritik dosya yolları — doğrudan incelenen içerikler

- **OIP — conveyor drive:** examples/parts/\_shared/conveyorDrive.js<br>Rampalı hız komutu, velocityTag, pulseTag ve encoderTag üretimi. Encoder mesafesi simülasyon zamanı üzerinden biriktiriliyor. Pulse çözünürlüğü simHz/scan sıklığına bağlı; varsayılan ramp değerleri gerçek makine ölçümü değil.<br>https://github.com/Open-Industry-Project/Open-Industry-Project/blob/main/examples/parts/\_shared/conveyorDrive.js

- **OIP — roller conveyor:** examples/parts/roller-conveyor/part.js<br>Silindirli konveyör geometrisi ve paylaşılan sürüş yardımcılarının kullanımı. Kaynak dosya doğrulandı.<br>https://github.com/Open-Industry-Project/Open-Industry-Project/blob/main/examples/parts/roller-conveyor/part.js

- **OIP — photoeye:** examples/parts/diffuse-sensor/part.js<br>ctx.sense() ile ürün varlığı, BOOL presence tag, diffuse/retro-reflective simülasyon modları ve normally-closed sinyal tersleme. Gerçek sensör sürücüsü değildir.<br>https://github.com/Open-Industry-Project/Open-Industry-Project/blob/main/examples/parts/diffuse-sensor/part.js

- **OIP — color sensor:** examples/parts/color-sensor/part.js<br>Algılanan renk listesini INT koduna çevirir; 0, eşleşme yok veya ürün algılanmıyor anlamına gelebilir. Varlık sinyaliyle birlikte yorumlanmalı.<br>https://github.com/Open-Industry-Project/Open-Industry-Project/blob/main/examples/parts/color-sensor/part.js

- **OIP — motor fault test:** examples/projects/start-stop-motor/tests/motor-fault.test.json<br>actuatorDead arızası, MotorFault, Run kesilmesi, reset ve yeniden başlatma kontrolleri. Test tanımı gerçek donanım kabul testi değildir.<br>https://github.com/Open-Industry-Project/Open-Industry-Project/blob/main/examples/projects/start-stop-motor/tests/motor-fault.test.json

- **OIP — motor test manifest:** examples/projects/start-stop-motor/project.json<br>start-stop, motor-fault, feedback-lost ve comms-loss test dosyalarını projeye bağlar.<br>https://github.com/Open-Industry-Project/Open-Industry-Project/blob/main/examples/projects/start-stop-motor/project.json

- **OIP — six-axis robot:** examples/parts/six-axis-robot/README.md<br>Job numarası + Execute edge, Done, Enable ve vakum/çıkış/waypoint adımlarıyla istifleme demosu. README ilgili robot job ve palletizer testlerini gösterir; sertifikalı güvenlik ya da gerçek robot sürücüsü değildir.<br>https://github.com/Open-Industry-Project/Open-Industry-Project/blob/main/examples/parts/six-axis-robot/README.md

- **OSOlogic — MCU Makefile:** firmware/osodb-mcu/Makefile<br>make host ve make test; C99 portable core ve test\_osodb\_embedded.c ile masaüstü doğrulama. Donanım/RTOS gerektirmeyen host yolu belirtilmiş.<br>https://github.com/OSOlogic/platform/blob/main/firmware/osodb-mcu/Makefile

- **OSOlogic — sandbox core:** sandbox/core/oso\_core.py<br>MariaDB tags hub; GET /tags, GET /var/{key}, PUT /var/{key}; asyncua kurulu ve etkinse OPC UA namespace urn:osologic:sandbox. Kod yorumuna göre x86\_64 referans sandbox; C++ runtime değil.<br>https://github.com/OSOlogic/platform/blob/main/sandbox/core/oso\_core.py

- **Sorter karşılaştırması:** README.md<br>OpenPLC ST state machine, FUXA/Modbus TCP HMI, iki foto-eye istasyonu, üç hat ve iki pnömatik itici. Simülasyon-only; bir kabul senaryosu blocked.<br>https://github.com/ricolazzami/decodelabs-conveyor-sorter

## 4. Kritik doğrulama boşlukları

- OIP roller conveyor, photoeye ve color sensor dosyaları kaynak düzeyinde doğrulandı. blade-stop dosya yolu bu turda doğrulanamadı; kesim istasyonu için henüz kanıtlanmış bir kesici kontrol modülü olarak listeye alınmamalı.

- OIP ile OSOlogic arasında hazır, çalışan bir bağlantı doğrulanmadı. İlk entegrasyon deneyi tek bir BOOL varlık tag’i veya REAL encoder değeri üzerinden REST/OPC UA adaptörü ile yapılmalı; tag isimleri ve yazma/okuma yönleri açıkça belgelenmeli.

- Kesim istasyonu için özel durum makinesi gerekir: ürün varlığı → enkoder referansını latch etme → hedef mesafeye kadar ilerleme → kontrollü duruş → kesim komutu → tamamlandı/arıza geri bildirimi. Bu, mevcut repolarda uçtan uca test edilmiş özellik değil; önerilen geliştirme.

- İstifleme demosu simülasyon davranışı sağlar; vakum, sıkışma algılama, kapı kilidi, acil durdurma ve güvenlik PLC’si için gerçek donanım ve risk değerlendirmesi gerekir.

- Lisans, bakım etkinliği, sürüm/commit ve tüm bağımlılıklar entegrasyon öncesinde repo başına yeniden kaydedilmeli. Özellikle AGPL etkileri OSOlogic bileşenleri için ayrıca incelenmeli.

## 5. Önerilen doğrulama sırası

1. OIP içinde roller conveyor + photoeye kur; ürünün algılanma ve encoderTag mesafesini bir testle kontrol et.

2. start-stop-motor test paketindeki motor-fault senaryosunu çalıştır; beklenen tag geçişlerini test raporuna kaydet.

3. Kesim öncesi duruş için ayrı bir PLC durum makinesi ve test senaryoları tanımla; aşma mesafesi/ramp etkisini simülasyonda ölç.

4. OIP six-axis robot job/palletizer testlerini çalıştır; ürün sayısı ve Done/Enable davranışını kaydet.

5. OSOlogic için make host ve make test sonuçlarını kaydet; sandbox tag arayüzünün kurulum gereksinimlerini doğrula.

6. Son olarak tek bir tag üzerinde OIP ↔ adaptör ↔ OSOlogic veri alışverişi kur; yalnızca otomatik test geçerse “entegrasyon doğrulandı” de.

## 6. Sonuç / ürün kararı

Ürün-1’in ilk prototip omurgası olarak OIP simülasyonu seçilsin; OSOlogic ayrı bir kontrol/veri arayüzü deneyi olarak kalsın. Kesim modülü ve OIP–OSOlogic bağlantısı henüz doğrulanmış bileşenler değil, açık geliştirme kalemleridir. Bu rapor, incelenen dosyaların kaynak düzeyindeki bulgularını ve doğrulanmamış noktaları birbirinden ayırır.

## Not: klasöre yükleme durumu

Bu oturumda Google Drive/Ürün-1 klasörüne yazma yetkisi veren bağlı bir Drive aracı bulunmadığı ve hedef klasörün doğrudan URL/kimliği erişilebilir olmadığı için rapor klasöre yüklenmiş sayılmaz. Bu dosya yüklemeye hazır rapor çıktısıdır; Drive bağlantısı/klasör erişimi sağlandığında hedefe aktarılmalıdır.
