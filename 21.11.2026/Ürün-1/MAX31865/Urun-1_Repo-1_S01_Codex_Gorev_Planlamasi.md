# Ürün-1 / Repo-1 / S01 — Codex Görev Planlaması

**Tarih:** 30.11.2026 · **Revizyon:** v1.0  
**Durum:** NOT_RUN · yürütme değil görev sözleşmesi

## 1. Codex görevi ve çalışma sınırı

Hedef: `solar-cooker-UHasselt/kicad-adafruit-max31865` referans tasarımının dijital yeniden üretimi için mevcut yerel çalışma alanında izlenebilir, tekrar edilebilir ve kullanıcı tarafından incelenebilir bir uygulama paketi hazırlamak. Aday commit `ec28dd515b9990b123d7c3812e8ce4b4e6359162`. S01 dışına çıkma.

Codex öncelikle envanter, dokümantasyon, komut planı ve gerçek kanıt kayıtlarından sorumludur. Kullanıcı KiCad üzerindeki tasarım incelemesini ve varsa bağımsız çizim çalışmasını gerçekleştirir. CLI denetim/export komutları yalnız kullanıcı tarafından yetkilendirilmiş yerel uygulama oturumunda, ayrı çalışma kopyası üzerinde çalıştırılır. Paket kurulumu, sistem ayarı, kaynak değişikliği, yeni bağımsız repo, GitHub push/PR/release ve fiziksel sipariş yok. Mevcut çalışma alanı, dosyalar ve repo yerleşim politikası korunur. `AGENTS.md` ve mevcut çalışma talimatlarını oku; çatışma varsa REPORT/STOP. S02–S06, yeni kart tasarımı, FabGate/TraceWing geliştirme ve K1 kabulü kapsam dışıdır.

## 2. Pozisyon bazlı görev zinciri

Bir Codex oturumunda sıralı görevler tercih edilir; ayrı ajanlar ancak ihtiyaç varsa kullanılır. G0 → G1 → G2A/G2B → G3 kapıları sırasıyla yürütülür. Bir kapı geçilmeden bağımlı göreve başlanmaz.

| Görev | Öncelik / pozisyon | Girdi ve yapılacak iş | Çıktı / kabul |
|---|---|---|---|
| T00 | P0 / P1 Preflight Auditor | Mevcut kökü, AGENTS.md, manifesti, Git durumunu, izinli yolları ve kurulu araçları oku. | `preflight` kaydı: repo yolu, HEAD, git status, KiCad/KiBot sürümleri veya UNKNOWN. G0. |
| T01 | P0 / P1 Reference Inventory | Aday commit'i ve gerçek kaynak ağacını doğrula; LICENSE, README, .gitmodules, .kicad_pro/.sch/.pcb/.dru, config.kibot.yml, fp-lib-table, sym-lib-table ve workflow dosyalarını mevcutsa envanterle. | Kaynak manifesti ve bağımlılık haritası; yoksa açık MISSING/BLOCKED. G0. |
| T02 | P0 / P2 Workspace Integrator | Mevcut referans/çalışma kopyası düzenini kontrol et; REUSED/CREATE/CONFLICT raporu çıkar. Orijinal kaynak hashlerini kaydet. | Değişiklik planı ve önceki hash listesi; çalışma kopyası doğrulanır. G1. |
| T03 | P1 / P3 Product Scaffold Engineer | Kullanıcının KiCad incelemesi için şema/PCB kontrol listesi ve bileşen/net/footprint kayıt şablonu hazırla. Gerçek kaynakları okumadan pin veya devre bloğu icat etme. | `design-review` notu; ekran görüntüleri ve kullanıcı incelemesi için boş alanlar. G2A. |
| T04 | P0 / P3 | Mevcut KiBot/CI ayarları, üretici kuralları, katmanlar, PTH/NPTH rolleri, BOM/CPL sözleşmesini incele. Tek üretici ve sürüm için aday export planı üret. | `manufacturing-profile` ve `reproduce.md`; üretici onayı yoksa BLOCKED. G2B. |
| T05 | P1 / P3 | Yetkili çalışma kopyasında KiCad CLI ERC/DRC ve seçilen export komutları; izin yoksa kullanıcıya komutları bırak. Her koşu için yeni çıktı dizini. | Ham JSON/loglar, Gerber/drill/BOM/CPL; beklenen/gerçekleşen manifest. G3A. |
| T06 | P0 / P4 Verification & Receipt Auditor | İkinci temiz koşu, kaynak hashleri ve çıktı farkları; kullanıcı GerbView incelemesi ve teslim kabulü. | A01–A06 durumları, fark raporu, açık engeller, teslim özeti. G3B. |

## 3. Kaynak ve komut kontrolü (Windows PowerShell)

Aşağıdaki örnekler yürütülmüş değildir; gerçek dosya isimleri ve çalışma dizini T00/T01'de doğrulanmalıdır. Mevcut repo yoksa klonlama yalnız kullanıcının onayladığı yerel yerleşim altında yapılır; uzak repo değişmez. Commit/alt modül doğrulaması yapılmadan `main` dalı güncel referans olarak varsayılmaz.

```powershell
# Salt okunur preflight (mevcut repo kökünde)
git status --short
git rev-parse HEAD
git ls-tree --name-only HEAD
git submodule status
Get-Command kicad-cli -ErrorAction SilentlyContinue
kicad-cli version
Get-Command kibot -ErrorAction SilentlyContinue
```

Aday commit yerelde yoksa, gerekli fetch/clone işlemini ve alt modül kaynaklarını kullanıcıya bildir. Temiz olmayan kaynak repo üzerinde checkout, reset, clean, stash veya otomatik düzeltme yapma. `git ls-tree` alt modül ağacının içini tek başına doğrulamaz. Gerçek LICENSE içeriğini kontrol et.

Örnek KiCad CLI denetimi ve export; `<OUT>` yerine gerçek, kaynak ağacının dışında bulunan yeni bir dizin kullan. PowerShell komutlarına yer tutucu olduğu gibi girilmez. Çıktı dizini önceden oluşturulur. KiCad sürümünün `--help` çıktısıyla seçenekler doğrulanır.

```powershell
kicad-cli sch erc --help
kicad-cli pcb drc --help
kicad-cli pcb export gerbers --help
kicad-cli pcb export drill --help
kicad-cli sch export bom --help
kicad-cli pcb export pos --help
```

Örnek uygulama:

```powershell
# $out: onaylı, kaynak ağacı dışındaki yeni çalışma dizini
# Kaynak adları doğrulandıktan sonra:
kicad-cli sch erc --format json --exit-code-violations -o "$out/erc.json" MAX31865.kicad_sch
kicad-cli pcb drc --format json --exit-code-violations -o "$out/drc.json" MAX31865.kicad_pcb
kicad-cli pcb export drill --format excellon --excellon-separate-th -o "$out/" MAX31865.kicad_pcb
```

Gerber katman listesi, BOM alanları/ayırıcı, CPL taraf/orijin/birim/rotasyon ve varyant seçenekleri gerçek üretici profiline göre T04'te oluşturulur. PTH/NPTH rolleri kartta gerçekten bulunan deliklere göre belirlenir. KiBot yalnız kurulu ve sürümü uyumluysa, gerçek yapılandırma okunup güvenli çıktı dizini belirlenmişse kullanılır; hazır CI iş akışlarını körü körüne çalıştırma. `--exit-code-violations` nedeniyle bulunan ihlaller ile araç hatalarını ayır. Hata kodunu her komuttan hemen sonra kaydet; nonzero sonucu sessizce başarılı sayma.

## 4. Görev kayıt sözleşmesi

Her görev için aşağıdaki alanları doldur. Gerçek olmayan çıktılar üretme. Kaynak ve çalışma kopyasının hash kapsamına ilgili proje dosyaları/bağımlılıklar dahil edilir; oluşturulan çıktı dizini kaynak ağacından ayrı tutulur.

```json
{
  "task_id": "T00",
  "status": "NOT_RUN",
  "reference_commit": null,
  "input_hashes": [],
  "tool_versions": {},
  "changed_files": [],
  "command": null,
  "exit_code": null,
  "expected": "Mevcut çalışma alanı ve araç envanteri",
  "observed": null,
  "evidence_paths": [],
  "blocker": null,
  "next_task": "T01"
}
```

Durumlar: NOT_RUN, RUNNING, PASS, FAIL, BLOCKED, SKIPPED. SKIPPED yalnız kapsam dışı/uygulanamaz gerekçesi ile kullanılabilir; zorunlu kabul için PASS değildir. `PASS` yalnız ilgili görevin belgelenmiş kabul ölçütünü gösterir. A/B çıktılarında tarih/sıra gibi değişken alanlar varsa ham dosyalar korunur; normalizasyon gerekçesi kaydedilir, byte eşliği ile semantik eşlik ayrı gösterilir.

## 5. Codex'e verilecek başlangıç emri

> Ürün-1/Repo-1/S01 İş Akışı Raporu ve bu Görev Planlaması belgesini esas al. İlk olarak T00–T01'i salt okunur gerçekleştir. Mevcut standart çalışma alanı, Git durumu, AGENTS.md, aday kaynak commit'i, lisans, alt modül/kitaplık ve KiCad/KiBot sürümlerini doğrula. Her bulguyu gerçek dosya yolu ve kanıtıyla yaz. Kaynağı değiştirme, yeni GitHub reposu açma, push/PR, paket kurulumu veya fiziksel sipariş yapma. T02 için REUSED/CREATE/CONFLICT planını çıkar; çatışma veya doğrulanamayan kaynakta BLOCKED durumunu bildir. Kullanıcının KiCad incelemesi için T03 kontrol listesini, tek üretici profili için T04 komut planını hazırla. Kullanıcı yetkisi ve G2 kapıları tamamlanmadan T05–T06 export/test koşularını başlatma. Tüm koşulmamış testler NOT_RUN olarak kalacak. S02, K1 ve başka repoların geliştirme kapsamına girme. Son teslimde gerçek görev kayıtlarını, açık engelleri ve bir sonraki adımı ver.

## 6. Kaynak dayanakları

- [S01 referans repo aday commit'i](https://github.com/solar-cooker-UHasselt/kicad-adafruit-max31865/tree/ec28dd515b9990b123d7c3812e8ce4b4e6359162)
- [Repo-1 yeni araştırma kaydı](https://docs.google.com/document/d/1F4vNmMPA05C0lJY79enC8M4yaNvmJI7q/edit)
- [Gofret hattı dijitalleşmesi PDF](https://drive.google.com/file/d/1LKJurpIh0Ouw8rs2AnmxuEpindKdRwOM/view)
- [KiCad 10 CLI](https://docs.kicad.org/10.0/en/cli/cli.html)
- [Mevcut Ürün-1 K1 planı](https://docs.google.com/document/d/1JdFmHQaUywV46Mu140AoAYKAwzJPz__F/edit) (yalnız sınır referansı)

Bu rapor hiçbir yerel komutun çalıştırıldığını, commit'in doğrulandığını veya kabulün tamamlandığını ileri sürmez. Kaynak revizyonu, araç sürümü, üretici profili ve bağımlılıklar yerelde kesinleşecektir.
