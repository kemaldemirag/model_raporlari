**ÜRÜN 5 · 01 ARALIK 2026**

# Sensör Veri Doğrulama Tezgâhı Ürün Raporu

Ham sensör verisi üzerinde filtre, eşik ve kalibrasyon değişikliklerini sentetik ve kayıtlı fixture'larla karşılaştıran yerel kanıt tezgâhı

**Ürün kararı**

**Tek bir sensör ailesi için örnekleme hızını, birimi, ADC ve köprü parametrelerini, zaman damgası kuralını ve kabul eşiklerini sabitleyen; sentetik fixture'lar ile müşterinin kayıtlı ham verisini baseline ve aday sinyal işleme zincirinden ayrı ayrı geçiren; gürültü, oturma süresi, sapma, saturasyon payı, yanlış tetik ve veri kalitesi metriklerini ön kayıtlı eşiklerle PASS, FAIL, BLOCK veya INCONCLUSIVE olarak raporlayan; sonucu ham veri, seed, sürüm ve hash ile teslim eden yerel doğrulama ürünü.**

**Birincil kullanıcı:** Tartım, titreşim ve çevresel ölçüm cihazı geliştiren küçük gömülü ekipler, sensör entegratörleri ve firmware danışmanları

**İlk teslim:** Tek sensör ailesi (yük hücresi / tartım), tek işleme zinciri ve iki sürüm için ücretli karşılaştırma pilotu

**Kanıt düzeyi:** Ürün hipotezi (K0-D) — Sentetik ve kayıtlı veri üzerinde yazılım doğrulamasıdır; fiziksel sensör doğruluğu, kalibrasyon veya saha dayanımı kanıtı değildir

**Bağımsızlık:** Ürün 1–4'ten bağımsızdır; yalnız ortak üç klasörden (Araştırma Kayıtları, Referans Listeler, İş İlanları) beslenir

**Drive işlemi:** Model Raporları / Ürün-5 altına yazıldı — 01.12.2026

## 1 Yönetici kararı

Ürün 5 olarak Sensör Veri Doğrulama Tezgâhı seçilmiştir. 21.11.2026 kapsamındaki üç ortak klasörün üçünde de dengeli destek bulan aday budur. Araştırma Kayıtları üç fixture ailesini zaten tanımlıyor: titreşim, yük hücresi ve veri kalitesi. Referans Listeler köprü ön ucu, titreşim düğümü ve saha veri kaydı için açık referanslar içeriyor. İş İlanları tartım, yük hücresi, titreşim ve robot sensör veri kalitesi taleplerini birden fazla ilanda gösteriyor.

Ürün genel amaçlı bir veri platformu değildir. Müşterinin sinyal işleme kodundaki bir değişikliğin (filtre katsayısı, ortalama penceresi, eşik, kalibrasyon katsayısı, örnekleme hızı) ölçüm davranışını nasıl değiştirdiğini aynı girdiler üzerinde gösterir. Sentetik fixture'lar bilinen doğru cevabı sağlar; müşterinin kayıtlı ham verisi gerçek gürültü ve kusurları taşır. İkisi ayrı kanıt sınıflarında raporlanır.

İlk ürün dilimi yük hücresi ve tartım zinciridir. Bu aile hem en fazla ilan sinyaline hem de karşılaştırılabilir bir üretici referans ölçümüne sahiptir. TI ADS123x uygulama örneğinde dört örnekli hareketli ortalama, gürültüsüz sayımı yaklaşık 85 binden 135 bine çıkarırken oturma süresini 500 ms'den 900 ms'ye uzatıyor. Ürünün kullanıcıya göstereceği karar tam olarak bu ödünleşimdir. Sayılar TI'nin ölçüm düzenine aittir; bu ürünün sonucu değildir.

### Seçim gerekçesi — üç ortak klasör

| **Klasör** | **Doğrudan bulgu** | **Ürün etkisi** |
| --- | --- | --- |
| Araştırma Kayıtları | Sensor Design ekinde FX-01 titreşim (500 SPS, 125 örneklik RMS penceresi, PWM girişimi, clipping), FX-02 yük hücresi (köprü ofseti, kazanç, ADC aralığı, saturasyon) ve FX-03 veri kalitesi (stale ölçüm, arızalı sensör, bağlantı kaybı) senaryoları; 28.11 tartım deneyi önerisi; Waterius darbe sayacı ve yeniden gönderme testi | Donanımsız K1 fixture'ları hazır tanımlı |
| Referans Listeler | TI TIDA-00765 köprü ön ucu, Open Vibration Node, piezo yük yükselteci AFE, ENTS saha veri kaydı, CapSensing FDC2214 | Fixture parametreleri ve referans mimariler |
| İş İlanları | Upwork tartım danışmanlığı (aktif, işe alım 0); ESP32 + HX711 yük hücresi PCB/kasa (JOB-E02); robot eğitim verisi video + sensör QC hattı (JOB-D01); tarım donanımı prototipi ve golf topu sensörü (U25-004, U25-003) | Birden fazla bağımsız talep yönü |

### Değerlendirilen diğer adaylar

Devre Tolerans ve Simülasyon Kanıt Paketi tek çalıştırılmış kanıta (ngspice RC ve tolerans köşeleri) sahip aday olarak güçlüdür; ancak Referans Listeler ayağı zayıftır. ECAD–MCAD Uyum Kontrolü üç klasörde iz bırakır, fakat hiçbir aracı denenmemiştir. İkisi sonraki ürün adayları olarak korunur.

## 2 Müşteri ve kullanım sınırı

### Birincil müşteri

- Tartım, dolum veya kuvvet ölçen cihazın firmware'inde filtre ya da kalibrasyon değiştiren küçük gömülü ekipler

- Titreşim veya olay algılama eşiğini sahaya çıkmadan önce bilinen sinyallerle sınamak isteyen sensör entegratörleri

- Müşteriye ölçüm algoritmasıyla birlikte yeniden çalıştırılabilir doğrulama paketi teslim etmek isteyen firmware danışmanları

- Çoklu sensör kayıtlarında zaman damgası kayması, eksik ve yinelenen örnek kontrolü isteyen veri ekipleri

### Kullanıcının tamamlamak istediği iş

Sinyal işleme kodundaki bir değişikliğin gürültüyü, tepki süresini, sapmayı ve yanlış alarm oranını nasıl etkilediğini aynı girdiler üzerinde görmek; değişikliği önceden belirlenmiş kabul eşiklerine bağlamak; başarısız durumu seed, fixture ve ham veriyle tekrar üretmek.

### Kapsam dışı iddialar

- Fiziksel sensörün, köprünün veya ADC'nin doğruluğu, sıcaklık kayması ya da uzun dönem kararlılığı

- Yasal metroloji onayı, ticari tartı sertifikası veya kalibrasyon laboratuvarı yerine geçme

- Analog ön uç, PCB yerleşimi veya EMC kaynaklı gürültünün tasarım düzeyinde çözümü

- Sentetik fixture başarısından saha performansı veya ürün güvenilirliği çıkarımı

- Müşteri ham verisinin izinsiz saklanması, portfolyoda kullanılması veya üçüncü taraf servise gönderilmesi

## 3 Ürün mimarisi

| **Katman** | **Bileşen ve işlev** | **Çıktı** |
| --- | --- | --- |
| Girdi sözleşmesi | Örnekleme hızı, birim, ADC bit sayısı ve tam ölçek, kazanç, köprü uyarımı, zaman damgası kaynağı ve kuralı | Sürümlü sensör sözleşmesi |
| Fixture üretici | Sıfır yük, bilinen yük basamağı, yavaş kayma, beyaz ve dar bant gürültü, saturasyon, eksik ve yinelenen örnek, geri giden zaman damgası; sabit seed | Etiketli sentetik veri ve beklenen sonuç |
| Kayıtlı veri girişi | Müşteri ham kaydı; birim ve örnekleme doğrulaması; salt okunur kopya ve hash | REPLAY sınıfı girdi |
| İşleme koşucusu | Baseline ve aday sinyal işleme zinciri aynı girdide ayrı süreçte çalışır; Python referansı veya host derlemeli C kodu | Zaman hizalı çıktı serileri |
| Metrik motoru | Tepe-tepe gürültü, gürültüsüz sayım, oturma süresi, sabit hata ve sapma, saturasyon payı, yanlış ve kaçırılan tetik, veri kalite bayrakları | Makinece okunur metrikler |
| Karşılaştırma | Ön kayıtlı eşikler; baseline ile aday farkı; kasıtlı bozuk aday | PASS, FAIL, BLOCK, INCONCLUSIVE |
| Kanıt paketi | Girdi hash'i, fixture seed'i, kod commit'i, araç sürümü, komut, çıkış kodu, ham ve normalize sonuç, grafikler | Bağımsız yeniden koşu paketi |

### Kanıt sınıfları

| **Sınıf** | **Ne gösterir** | **Ne göstermez** |
| --- | --- | --- |
| SYNTHETIC | Bilinen doğru cevaplı girdide algoritma davranışı | Gerçek sensör gürültüsü ve kusurları |
| REPLAY | Müşterinin kayıtlı ham verisinde algoritma farkı | Kaydın temsil gücü, sensör doğruluğu |
| BENCH | Gerçek sensör ve referans yükle ölçülen davranış | Saha koşulları ve uzun dönem kararlılık |
| FIELD | Sahada tanımlı süre ve koşulda sonuç | Başka saha ve kurulumlara genelleme |

MVP yalnız SYNTHETIC ve REPLAY sınıflarını üretir. BENCH ve FIELD ayrı kabul planı gerektirir.

## 4 İlk ürün kapsamı

### MVP teslimleri

- Tek sensör ailesi: yük hücresi ve köprü, 24 bit sınıfı ADC veri modeli

- Sensör sözleşmesi şeması ve doğrulayıcısı; eksik alan varsa koşu başlamadan BLOCK

- FX-02 fixture seti: sıfır yük, bilinen yük basamakları, ofset ve kazanç hatası, saturasyon, yavaş kayma

- FX-03 veri kalite seti: eksik, yinelenen ve sırası bozuk örnek, geri giden zaman damgası, bayat ölçüm

- Baseline ve aday için ayrı süreçte koşu; Python referans zinciri; isteğe bağlı host derlemeli C adaptörü

- Metrik JSON, karşılaştırma tablosu, grafikli HTML rapor ve evidence manifest

- Yerel tek komutlu koşu ve müşteri ortamında çalıştırma yönergesi

### MVP dışında

- Titreşim ve olay algılama ailesi (FX-01); ikinci dilim olarak planlanır

- Gerçek zamanlı donanım içi test, HIL veya sensör karakterizasyon düzeneği

- Bulut veri platformu, büyük video ve çoklu kamera hattı

- Otomatik filtre tasarımı veya müşteri algoritmasının yeniden yazılması

- Makine öğrenmesi tabanlı anomali modeli

## 5 Doğrulama planı

Aşağıdaki sayılar ölçülmüş ürün sonucu değildir. K1 başlamadan önce ön kayda alınacak önerilen kabul hedefleridir; fixture parametreleri ve eşikler aday algoritma görülmeden kilitlenir.

| **Aşama** | **Test** | **Önerilen kabul hedefi** |
| --- | --- | --- |
| K1 sözleşme | Sensör sözleşmesi alanları | Zorunlu alanların tamamı dolu; birim veya örnekleme belirsizse koşu başlamadan BLOCK |
| K1 fixture | Sentetik veri üretimi | Aynı seed ile bayt düzeyinde aynı veri; her fixture'ın beklenen sonucu önceden kayıtlı |
| K1 referans | Filtresiz ve dört örnekli ortalama zinciri | Gürültü azalması ve oturma süresi uzaması yönü analitik beklentiyle aynı; sayısal fark önceden kilitli toleransta |
| K1 basamak | Bilinen yük basamakları | Oturma süresi ve son değer hatası her basamakta önceden kilitli eşik içinde |
| K1 saturasyon | Tam ölçek ve aşımı | Saturasyon her durumda bayraklanır; kırpılmış örnek geçerli ölçüm sayılmaz |
| K1 veri kalitesi | Eksik, yinelenen, sırası bozuk örnek ve geri giden zaman damgası | Her enjekte kusur ayrı bulgu sınıfında yakalanır; gizli düzeltme yok |
| K1 negatif | Kasıtlı bozuk aday (yanlış katsayı, yanlış birim, eksik ölçek) | Her mutasyon beklenen metrikte FAIL |
| K1 tekrar | İki temiz koşu | Normalize metrikler, karar ve artefakt hash listesi eşdeğer |
| K2 holdout | Geliştirmede kullanılmayan fixture ve kayıt | Aday görülmeden kilitlenen sette beklenen PASS ve FAIL sınıfları doğru |
| K2 replay | Bağımsız kaynaklı kayıtlı ham veri | Veri kalite kusurları ve algoritma farkı ayrı raporlanır |
| K3 pilot | Müşteri ham verisi ve iki sürüm | Müşteri temiz ortamında tek komutla aynı karar ve kabul edilen kanıt paketi |

## 6 Sekiz haftalık geliştirme planı

| **Hafta** | **Çıktı** | **Çıkış kapısı** |
| --- | --- | --- |
| 1 | Kapsam, sensör sözleşmesi şeması, veri gizliliği ve lisans matrisi | Genel platform iddiası yok; tüm girdi alanları yazılı |
| 2 | FX-02 sentetik fixture üretici ve beklenen sonuç kayıtları | Aynı seed ile aynı veri; fixture birim testleri PASS |
| 3 | Python referans işleme zinciri ve koşucu | Filtresiz ve ortalamalı zincir ayrı süreçte çalışır |
| 4 | Metrik motoru: gürültü, oturma, sapma, saturasyon | Analitik beklentiyle yön ve tolerans eşleşmesi |
| 5 | FX-03 veri kalite fixture'ları ve bulgu sınıfları | Enjekte edilen her kusur ayrı bulgu |
| 6 | Karşılaştırıcı, kasıtlı bozuk adaylar ve kanıt manifesti | Mutasyonların tamamı FAIL; iki temiz koşu eşdeğer |
| 7 | HTML rapor, kilitli holdout ve bağımsız tekrar | Test yazarının görmediği sette K2 kararı |
| 8 | Tek sensörlü ücretli pilot SOW ve müşteri devir paketi | NDA, veri saklama ve kabul koşulları yazılı |

## 7 Ticari pilot

İlk satış biçimi yazılım lisansı değil, tek sensör ailesi ve iki sürüm için sabit kapsamlı karşılaştırma pilotudur. Müşteri sensör sözleşmesini, ham veri kaydını, baseline ve aday sinyal işleme kodunu ve kabul edeceği metrikleri sağlar. Teslim; doldurulmuş sözleşme, fixture seti, iki koşu ailesi, metrik karşılaştırması, veri kalite bulguları, HTML rapor ve yeniden koşu manifestidir.

### Doğrulanacak ticari varsayımlar

- Müşteri genel danışmanlık yerine tek değişiklik ve ölçütlü karşılaştırmayı satın alır

- Bilinen doğru cevaplı sentetik fixture ile kayıtlı verinin birlikte sunulması karar değerini artırır

- Yerel çalışma ve ham verinin dışarı çıkmaması satın alma engelini azaltır

- Firmware'in sonraki sürümünde aynı paket ikinci kez satın alınır

- Tartım ailesinden sonra titreşim ailesi için ayrı ödeme isteği oluşur

Kayıtlardaki ilan bütçeleri fiyat listesi değildir; tarihli talep sinyalidir. İlk teklif, sensör sözleşmesi tamamlandıktan sonra süre ve veri koşullarına göre sabit kapsamlandırılmalıdır.

## 8 Riskler ve durdurma kapıları

| **Risk** | **Kontrol** | **Durdurma veya yeniden tasarım kapısı** |
| --- | --- | --- |
| Sentetik veri yanılgısı | SYNTHETIC ve REPLAY sınıflarını ayrı raporla | Müşteri sentetik sonucu saha doğruluğu sayıyorsa kapsamı reddet |
| Belirsiz sensör sözleşmesi | Birim, örnekleme, ADC ve zaman damgası alanları zorunlu | Müşteri sözleşmeyi onaylamazsa koşu yok |
| Test yazarının algoritma hatasını kopyalaması | Bağımsız Python referansı, analitik beklenti ve mutant adaylar | Oracle aynı varsayımı paylaşıyorsa referansı değiştir |
| Kayıtlı verinin temsil gücü | Kayıt koşulları ve süresi manifeste; kalite bulguları ayrı | Kayıt eksik veya bozuksa algoritma kararı INCONCLUSIVE |
| Aşırı özelleştirme | Tek sensör ailesi ve tek zincir sınırı; adaptör eforunu ölç | Her pilot yeni veri biçimi ve adaptör istiyorsa ürün değil danışmanlık |
| Analog sorunun yazılımla gizlenmesi | Gürültü kaynağının analog olabileceğini raporda belirt | Müşteri donanım tasarımı çözümü bekliyorsa kapsam dışı |
| Müşteri verisi ve IP | Yerel çalışma, saklama süresi, silme kaydı | Yazılı hak yoksa veri saklama veya portfolyo kullanımı yok |
| Lisans | Referans repoların commit ve lisans matrisi | Uyumsuz lisanslı kod teslim paketine girerse dağıtımı durdur |

### Go no go kararı

Go: sentetik fixture'lar aynı seed ile aynı veriyi üretirse; referans zincir analitik beklentiyle eşleşirse; kasıtlı bozuk adayların tamamı yakalanırsa; iki temiz koşu aynı normalize sonucu verirse; metrikleri aday görülmeden kilitlemeyi kabul eden tek sensörlü ücretli pilot bulunursa ürün ilerler.

No go veya pivot: müşteri verileri ortak sözleşmeye indirgenemiyor, her iş yeni adaptör gerektiriyor, sentetik sonuçlar kayıtlı veride karar üretmiyor ya da alıcı fiziksel kalibrasyon veya sertifika bekliyorsa genel ürün durdurulur. Fixture ve metrik bileşenleri sensör veri inceleme hizmeti olarak korunur.

## 9 Açık konular

- MVP'nin yük hücresi ailesiyle mi, titreşim ailesiyle mi başlayacağı; bu rapor ilan sinyali ve referans ölçüm nedeniyle yük hücresini önerir

- Referans repoların commit SHA ve lisans kayıtları henüz sabitlenmedi

- Tartım ilanının güncel durumu ve saatlik ücreti doğrulanmadı

- Kayıtlı ham veri için açık lisanslı bir başlangıç veri seti seçilmedi

## 10 Kaynaklar

**A1:** [25.11 Sensor Design Araştırma Eki](https://drive.google.com/file/d/16kosQanS7Xt_pAy8OR8hDEkiiesNizZI/view) — FX-01, FX-02, FX-03 donanımsız doğrulama adayları

**A2:** [25.11 Araştırma Kayıtları Yeniden İnceleme ve Entegrasyon Notu](https://docs.google.com/document/d/1W7VbZSl8KWCd4zmPoCaaGNyXG0KU04BGExpZfZjTHk0/edit) — Sensor Validation Microbench fixture tanımı; 28.11 tartım deneyi önerisi; Waterius testi

**R1:** [25.11 Referans Listeler — Sensor Design, AnyShake ve Yüksek Hızlı ECAD](https://docs.google.com/document/d/1HAvsXbhbCUlsLZklsxx71rHHo443WDlwZxCgDMVbd0s/edit) — G25-03…G25-08, T25-01 ve önerilen fixture'lar

**R2:** [TI TIDA-00765](https://www.ti.com/tool/TIDA-00765) — Yük hücresi köprüsü ve düşük gürültülü analog ön uç; değerler üretici düzenine aittir

**R3:** [TI ADS123x uygulama ölçümü, §8.2.3](https://www.ti.com/lit/ds/symlink/ads1232.pdf#page=30) — Filtre ile gürültüsüz sayım ve oturma süresi ödünleşimi

**R4:** [Open Vibration Node](https://github.com/ammygo/open-vibration-node) — Titreşim düğümü ve cihaz üzerinde FFT; ikinci dilim referansı

**R5:** [Piezo Vibration Analog Front-End](https://github.com/esraaa71/piezo-vibration-analog-front-end) — Yük yükselteci ve LTspice; sonuçlar önceki devre revizyonuna ait

**R6:** [ENTS](https://github.com/jlab-sensing/ENTS) — Sensör arayüzü ve saha veri kaydı

**R7:** [Waterius v2.0.56-48](https://github.com/dontsovcmc/waterius/releases/tag/v2.0.56-48) — Darbe sayacı ve onay gelene kadar yeniden gönderme davranışı

**J1:** [Upwork tartım danışmanlığı](https://www.upwork.com/jobs/~022126325758068399328) — 28.11 kontrolünde aktif, işe alım 0

**J2:** [21.11 İş İlanları — Robotik Simülasyon, Sensör Veri QC ve ECAD](https://docs.google.com/document/d/18TaHGVJb4qanClGZ6TJ19CeJLiaM89sIvKSAG9yg_VM/edit) — JOB-D01 robot sensör veri QC, JOB-E02 ESP32 + HX711 yük hücresi

**J3:** [25.11 İş İlanları — PCB Review, Sensor Design ve Endüstriyel Firmware](https://docs.google.com/document/d/188KkKV3eMkYKWm5tJaoQfxfe4KcrLYW1xL9S44ynMYM/edit) — U25-003, U25-004 ve Sensor Validation Microbench eşlemesi

### Kaynak kullanım sınırı

İş ilanları tarihli ve tekil talep örnekleridir; pazar büyüklüğü, açık iş durumu veya satış başarısı kanıtı değildir. Üretici referans ölçümleri yalnız kendi test düzenlerine aittir. Açık kaynak depolar fixture ve mimari tasarımı için referanstır; kod kullanım hakkı her commit için ayrıca incelenir. Bu rapordaki kabul değerleri önerilen ön kayıt hedefleridir. Bu rapor hazırlanırken kod çalıştırılmadı, fixture üretilmedi ve ölçüm yapılmadı.
